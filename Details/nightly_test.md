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
+++ '[' -f /proc/723297/exe ']'
++++ readlink /proc/723297/exe
+++ _sp_exe=/usr/bin/bash
+++ tr -d 0123456789
+++ basename /usr/bin/bash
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
    llvm@16.0.6
    llvm@15.0.7
    gcc@13.3.0
    gcc@12.3.0
    gcc@11.4.0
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
==> The following compilers have been removed:

    gcc@=12.3.0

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
==> The following compilers have been removed:

    gcc@=11.4.0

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
==> Error: No compiler matches 'clang@15.0.7'
+ return 1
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
==> Skipping developer download of platoengine because its path /projects/NT_Morph/engine already exists.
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
==> Skipping developer download of platoanalyze because its path /projects/NT_Morph/analyze already exists.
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
==> Skipping developer download of morphormtests because its path /projects/NT_Morph/morphormtests already exists.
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
==> Skipping developer download of moris because its path /projects/NT_Morph/moris already exists.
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
+ echo '{"schemaVersion":1,"label":"Today is","message":"Wed Mar 26 01:04:36 AM MDT 2025","color":"blue"}'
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
==> Fetching https://mirror.spack.io/bootstrap/github-actions/v0.5/build_cache/linux-centos7-x86_64-gcc-10.2.1-clingo-bootstrap-spack-zcw5ieomfwwpzpzpabetix2plfqzpvwd.spec.json
==> Fetching https://mirror.spack.io/bootstrap/github-actions/v0.5/build_cache/linux-centos7-x86_64/gcc-10.2.1/clingo-bootstrap-spack/linux-centos7-x86_64-gcc-10.2.1-clingo-bootstrap-spack-zcw5ieomfwwpzpzpabetix2plfqzpvwd.spack
==> Installing "clingo-bootstrap@=spack~docs+ipo+optimized+python+static_libstdcpp build_system=cmake build_type=Release generator=make patches=bebb819,ec99431 arch=linux-centos7-x86_64" from a buildcache
==> Concretized 1 spec:
 -   4dmqrvl  morphormtests@main+analyze_tests~cuda+esp+hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu24.04-cascadelake
 -   uv4ie6x      ^cmake@3.31.6~doc+ncurses+ownlibs~qtgui build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu24.04-cascadelake
 -   l6t2yis          ^compiler-wrapper@1.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   vpci7qa          ^curl@8.11.1~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu24.04-cascadelake
 -   uqs7gzb              ^nghttp2@1.65.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   cw3cr5y                  ^diffutils@3.10 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   zti4jjs              ^openssl@3.4.1~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu24.04-cascadelake
 -   szkc3fa                  ^ca-certificates-mozilla@2025-02-25 build_system=generic arch=linux-ubuntu24.04-cascadelake
[e]  o7zs7e3          ^gcc@13.3.0~binutils+bootstrap~graphite~mold~nvptx~piclibs~profiled~strip build_system=autotools build_type=RelWithDebInfo languages='c,c++,fortran' arch=linux-ubuntu24.04-cascadelake
 -   ed2doxj          ^gcc-runtime@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
[e]  ysujhdc          ^glibc@2.39 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   vjvgwjc          ^ncurses@6.5~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu24.04-cascadelake
 -   qadovmf          ^zlib-ng@2.2.3+compat~new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   vff5uag      ^esp@126 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   7ugbipa          ^python@3.13.2+bz2+ctypes+dbm~debug+libxml2+lzma~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   veo5zzc              ^bzip2@1.0.8~debug~pic+shared build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   ti6fks5              ^expat@2.7.0+libbsd build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   hu2frpj                  ^libbsd@0.12.2 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ffsrir7                      ^libmd@1.1.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   mvvxewj              ^gdbm@1.23 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   zyk7kho              ^gettext@0.23.1+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   6cm7d52                  ^libiconv@1.17 build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   qcstlch                  ^libxml2@2.13.5~http+pic~python+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   4mzmttt                  ^tar@1.35 build_system=autotools zip=pigz arch=linux-ubuntu24.04-cascadelake
 -   umzwx36                      ^pigz@2.8 build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   2faxjep              ^libffi@3.4.6 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   6molb7i              ^readline@8.2 build_system=autotools patches=1ea4349,24f587b,3d9885e,5911a5b,622ba38,6c8adf8,758e2ec,79572ee,a177edc,bbf97f1,c7b45ff,e0013d9,e065038 arch=linux-ubuntu24.04-cascadelake
 -   yxouadf              ^sqlite@3.46.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   5jm52op              ^util-linux-uuid@2.40.4 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   cfiymq4              ^xz@5.6.3~pic build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   5ijyvta      ^gmake@4.4.1~guile build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   3qkhw6v      ^hdf5@1.12.2~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make patches=f42732a arch=linux-ubuntu24.04-cascadelake
 -   bl4efaf          ^openmpi@5.0.6+atomics~cuda~debug~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~lustre~memchecker~openshmem~romio+rsh~static~two_level_namespace+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu24.04-cascadelake
 -   otlsuye              ^autoconf@2.72 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   mo4p6wp                  ^m4@1.4.19+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu24.04-cascadelake
 -   y66f6za                      ^libsigsegv@2.14 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   hxjc46t              ^automake@1.16.5 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   2rxwb5r              ^hwloc@2.11.1~cairo~cuda~gl~level_zero~libudev+libxml2~nvml~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   52scqno                  ^libpciaccess@0.17 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   xa7kayi                      ^util-macros@1.20.1 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   uo5qivc              ^libevent@2.1.12+openssl build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   wz2psfj              ^libtool@2.4.7 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   p3wndik                  ^findutils@4.10.0 build_system=autotools patches=440b954 arch=linux-ubuntu24.04-cascadelake
 -   dgaexz4              ^numactl@2.0.18 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   fjtnteq              ^openssh@9.9p1+gssapi build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   sm4sxgz                  ^krb5@1.21.3+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   35prixr                      ^bison@3.8.2~color build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   3ebaoxp                  ^libedit@3.1-20240808 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   z4lbihg                  ^libxcrypt@4.4.38~obsolete_api build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   wammkz2              ^perl@5.40.0+cpanm+opcode+open+shared+threads build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   e5enhqx                  ^berkeley-db@18.1.40+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu24.04-cascadelake
 -   tkurpvf              ^pmix@5.0.5~munge~python build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   czsgynz          ^pkgconf@2.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   d2gbckr      ^numdiff@5.9.0~gmp~nls build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   uld22sr      ^platoanalyze@develop~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz+hex~ipo+meshmap+mpmd~omega-h~openmp+parallel+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu24.04-cascadelake
 -   yhebgip          ^arborx@v1.1~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu24.04-cascadelake
 -   b25vcoi          ^netlib-lapack@3.12.1~external-blas~ipo+lapacke+pic+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make patches=3059ebf,b1af8b6,e318340 arch=linux-ubuntu24.04-cascadelake
 -   m5cwbao          ^trilinos@15.0.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cxxstd=17 generator=make gotype=int arch=linux-ubuntu24.04-cascadelake
 -   pynzbsc              ^cgns@4.5.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make patches=0ecd9e4 arch=linux-ubuntu24.04-cascadelake
 -   s5eezwm              ^matio@1.5.26+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   vqc3iev              ^metis@5.1.0~gdb~int64~ipo~no_warning~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu24.04-cascadelake
 -   n7rbtkj              ^netcdf-c@4.9.2+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu24.04-cascadelake
 -   5yhwrf4                  ^c-blosc@1.21.5+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   c6czwcr                      ^lz4@1.10.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   22wq5yw                      ^snappy@1.2.1~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   xudp7td                  ^libaec@1.0.6~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   pzjugts                  ^zstd@1.5.6+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   tehyg6v              ^openblas@0.3.29~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu24.04-cascadelake
 -   vekudbl              ^parallel-netcdf@1.14.0~burstbuffer+cxx~examples+fortran+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   5c3aqt5              ^parmetis@4.0.3~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu24.04-cascadelake
 -   n4nlh2w              ^zlib@1.3.1+optimize+pic+shared build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   cgsdwjo      ^platoengine@develop~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu24.04-cascadelake
 -   32zbqcr          ^boost@1.87.0~atomic~charconv~chrono~clanglibcpp~cobalt~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~url~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96,e2d37f9 visibility=hidden arch=linux-ubuntu24.04-cascadelake
 -   wxxcjct          ^googletest@1.15.2~absl+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=14 generator=make arch=linux-ubuntu24.04-cascadelake
 -   sbbmwlt          ^ipopt@3.14.5+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   4lwxlpm              ^Tpmumps@3.0.4+metis build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   3yh2qy7          ^jsoncpp@1.9.6~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   ngarsiq          ^nlopt@2.9.1~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   yghbwap              ^python-venv@1.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   im63ad4              ^swig@4.1.1 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   oa65oo4                  ^pcre2@10.44~jit+multibyte+pic build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   qbcelkh          ^py-numpy@2.2.4 build_system=python_pip patches=873745d arch=linux-ubuntu24.04-cascadelake
 -   fsj6d7l              ^py-cython@3.0.11 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   2sbmeeh                  ^py-setuptools@76.0.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   cbizans              ^py-meson-python@0.16.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   bnn6eyy                  ^meson@1.7.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu24.04-cascadelake
 -   nteqzw2                      ^ninja@1.12.1+re2c build_system=generic patches=93f4bb3 arch=linux-ubuntu24.04-cascadelake
 -   ijxkxdm                          ^re2c@3.1 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ucuqisg                  ^py-packaging@24.2 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   bzvoc7q                      ^py-flit-core@3.10.1 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   fnngwb3                  ^py-pyproject-metadata@0.7.1 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   qv5octf              ^py-pip@24.3.1 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   rm4l7q3              ^py-wheel@0.45.1 build_system=generic arch=linux-ubuntu24.04-cascadelake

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
==> Installing compiler-wrapper-1.0-l6t2yiskka7k3jp5ra4nnhz5kg54mxyc [1/93]
==> No binary for compiler-wrapper-1.0-l6t2yiskka7k3jp5ra4nnhz5kg54mxyc found: installing from source
==> Fetching file:////projects/NT_Morph/spack/var/spack/repos/builtin/packages/compiler-wrapper/cc.sh
==> No patches needed for compiler-wrapper
==> compiler-wrapper: Executing phase: 'install'
==> compiler-wrapper: Successfully installed compiler-wrapper-1.0-l6t2yiskka7k3jp5ra4nnhz5kg54mxyc
  Stage: 0.33s.  Install: 0.00s.  Post-install: 0.02s.  Total: 0.36s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/compiler-wrapper-1.0-l6t2yiskka7k3jp5ra4nnhz5kg54mxyc
[+] /usr (external gcc-13.3.0-o7zs7e35k2jafv2375gqvls7me7y62d6)
[+] /usr (external glibc-2.39-ysujhdc2wnqecvwcyeft4ajinj6ki3bw)
==> Installing ca-certificates-mozilla-2025-02-25-szkc3fai6nnbzfm5imexv6yb636c3pqs [4/93]
==> No binary for ca-certificates-mozilla-2025-02-25-szkc3fai6nnbzfm5imexv6yb636c3pqs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/50/50a6277ec69113f00c5fd45f09e8b97a4b3e32daa35d3a95ab30137a55386cef
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2025-02-25-szkc3fai6nnbzfm5imexv6yb636c3pqs
  Stage: 0.57s.  Install: 0.00s.  Post-install: 0.01s.  Total: 0.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/ca-certificates-mozilla-2025-02-25-szkc3fai6nnbzfm5imexv6yb636c3pqs
==> Installing gcc-runtime-13.3.0-ed2doxjb5nvgrfgj6vxozb64f7jojfgx [5/93]
==> No binary for gcc-runtime-13.3.0-ed2doxjb5nvgrfgj6vxozb64f7jojfgx found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-13.3.0-ed2doxjb5nvgrfgj6vxozb64f7jojfgx
  Stage: 0.00s.  Install: 0.03s.  Post-install: 0.05s.  Total: 0.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/gcc-runtime-13.3.0-ed2doxjb5nvgrfgj6vxozb64f7jojfgx
==> Installing gmake-4.4.1-5ijyvtaysbxex424g3zafse2mivetssb [6/93]
==> No binary for gmake-4.4.1-5ijyvtaysbxex424g3zafse2mivetssb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-5ijyvtaysbxex424g3zafse2mivetssb
  Stage: 0.94s.  Install: 9.09s.  Post-install: 0.01s.  Total: 10.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/gmake-4.4.1-5ijyvtaysbxex424g3zafse2mivetssb
==> Installing boost-1.87.0-32zbqcrloquko4oxoeixxr26zymtttk6 [7/93]
==> No binary for boost-1.87.0-32zbqcrloquko4oxoeixxr26zymtttk6 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/af/af57be25cb4c4f4b413ed692fe378affb4352ea50fbe294a11ef548f4d527d89.tar.bz2
==> Fetching https://mirror.spack.io/_source-cache/archive/e2/e2d37f9e35e8e238977de9af32604a8e1c2648d153df1d568935a20216b5c67f
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Applied patch https://github.com/boostorg/context/commit/d11cbccc87da5d6d41c04f3949e18d49c43e62fc.patch?full_index=1
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.87.0-32zbqcrloquko4oxoeixxr26zymtttk6
  Stage: 32.79s.  Install: 1m 5.03s.  Post-install: 2.07s.  Total: 1m 39.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/boost-1.87.0-32zbqcrloquko4oxoeixxr26zymtttk6
==> Installing libffi-3.4.6-2faxjepjnscvuzpqkk4ehy6w3mi2mzcy [8/93]
==> No binary for libffi-3.4.6-2faxjepjnscvuzpqkk4ehy6w3mi2mzcy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b0/b0dea9df23c863a7a50e825440f3ebffabd65df1497108e5d437747843895a4e.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-2faxjepjnscvuzpqkk4ehy6w3mi2mzcy
  Stage: 0.78s.  Autoreconf: 0.00s.  Configure: 2.66s.  Build: 1.03s.  Install: 0.16s.  Post-install: 0.01s.  Total: 4.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/libffi-3.4.6-2faxjepjnscvuzpqkk4ehy6w3mi2mzcy
==> Installing util-macros-1.20.1-xa7kayi7j4qzimxn24wvqirdgsw6vhcu [9/93]
==> No binary for util-macros-1.20.1-xa7kayi7j4qzimxn24wvqirdgsw6vhcu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b308f62dce78ac0f4d9de6888234bf170f276b64ac7c96e99779bb4319bcef5.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-xa7kayi7j4qzimxn24wvqirdgsw6vhcu
  Stage: 0.49s.  Autoreconf: 0.00s.  Configure: 1.18s.  Build: 0.00s.  Install: 0.01s.  Post-install: 0.01s.  Total: 1.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/util-macros-1.20.1-xa7kayi7j4qzimxn24wvqirdgsw6vhcu
==> Installing zlib-1.3.1-n4nlh2wnak4et6pesjo5e6tahr7i6dnk [10/93]
==> No binary for zlib-1.3.1-n4nlh2wnak4et6pesjo5e6tahr7i6dnk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9a/9a93b2b7dfdac77ceba5a558a580e74667dd6fede4585b91eefb60f03b72df23.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-n4nlh2wnak4et6pesjo5e6tahr7i6dnk
  Stage: 0.83s.  Edit: 0.27s.  Build: 0.50s.  Install: 0.08s.  Post-install: 0.01s.  Total: 1.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/zlib-1.3.1-n4nlh2wnak4et6pesjo5e6tahr7i6dnk
==> Installing libmd-1.1.0-ffsrir77g5m4ourviblhftrl4qg72zqi [11/93]
==> No binary for libmd-1.1.0-ffsrir77g5m4ourviblhftrl4qg72zqi found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1b/1bd6aa42275313af3141c7cf2e5b964e8b1fd488025caf2f971f43b00776b332.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.1.0-ffsrir77g5m4ourviblhftrl4qg72zqi
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 2.12s.  Build: 0.81s.  Install: 0.14s.  Post-install: 0.02s.  Total: 3.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/libmd-1.1.0-ffsrir77g5m4ourviblhftrl4qg72zqi
==> Installing libsigsegv-2.14-y66f6zac7f2hhki62bwws6whikr476b5 [12/93]
==> No binary for libsigsegv-2.14-y66f6zac7f2hhki62bwws6whikr476b5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-y66f6zac7f2hhki62bwws6whikr476b5
  Stage: 0.79s.  Autoreconf: 0.00s.  Configure: 2.58s.  Build: 0.47s.  Install: 0.08s.  Post-install: 0.01s.  Total: 3.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/libsigsegv-2.14-y66f6zac7f2hhki62bwws6whikr476b5
==> Installing pcre2-10.44-oa65oo4fwnx2tp6ho62kceastcrpgosu [13/93]
==> No binary for pcre2-10.44-oa65oo4fwnx2tp6ho62kceastcrpgosu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d3/d34f02e113cf7193a1ebf2770d3ac527088d485d4e047ed10e5d217c6ef5de96.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.44-oa65oo4fwnx2tp6ho62kceastcrpgosu
  Stage: 1.14s.  Autoreconf: 0.00s.  Configure: 2.28s.  Build: 9.18s.  Install: 0.37s.  Post-install: 0.05s.  Total: 13.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/pcre2-10.44-oa65oo4fwnx2tp6ho62kceastcrpgosu
==> Installing pkgconf-2.3.0-czsgynz7rdtg4r5frakssivs35ervtu4 [14/93]
==> No binary for pkgconf-2.3.0-czsgynz7rdtg4r5frakssivs35ervtu4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3a/3a9080ac51d03615e7c1910a0a2a8df08424892b5f13b0628a204d3fcce0ea8b.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.3.0-czsgynz7rdtg4r5frakssivs35ervtu4
  Stage: 0.61s.  Autoreconf: 0.00s.  Configure: 1.65s.  Build: 0.84s.  Install: 0.14s.  Post-install: 0.02s.  Total: 3.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/pkgconf-2.3.0-czsgynz7rdtg4r5frakssivs35ervtu4
==> Installing numdiff-5.9.0-d2gbckr7r7wkgbwh37akguqbpkktn4ys [15/93]
==> No binary for numdiff-5.9.0-d2gbckr7r7wkgbwh37akguqbpkktn4ys found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-d2gbckr7r7wkgbwh37akguqbpkktn4ys
  Stage: 0.78s.  Autoreconf: 0.00s.  Configure: 2.56s.  Build: 0.13s.  Install: 0.27s.  Post-install: 0.02s.  Total: 3.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/numdiff-5.9.0-d2gbckr7r7wkgbwh37akguqbpkktn4ys
==> Installing openblas-0.3.29-tehyg6vnohbgqfygpvo55l24gchzg323 [16/93]
==> No binary for openblas-0.3.29-tehyg6vnohbgqfygpvo55l24gchzg323 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/38/38240eee1b29e2bde47ebb5d61160207dc68668a54cac62c076bb5032013b1eb.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.29-tehyg6vnohbgqfygpvo55l24gchzg323
  Stage: 4.32s.  Edit: 0.00s.  Build: 3m 46.21s.  Install: 1.60s.  Post-install: 0.11s.  Total: 3m 52.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/openblas-0.3.29-tehyg6vnohbgqfygpvo55l24gchzg323
==> Installing libiconv-1.17-6cm7d52k5johbgefcnaajku7sienafge [17/93]
==> No binary for libiconv-1.17-6cm7d52k5johbgefcnaajku7sienafge found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-6cm7d52k5johbgefcnaajku7sienafge
  Stage: 1.43s.  Autoreconf: 0.00s.  Configure: 8.11s.  Build: 7.62s.  Install: 0.38s.  Post-install: 0.03s.  Total: 17.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/libiconv-1.17-6cm7d52k5johbgefcnaajku7sienafge
==> Installing berkeley-db-18.1.40-e5enhqxmidlgpy3l2wuj33vxkunhxa76 [18/93]
==> No binary for berkeley-db-18.1.40-e5enhqxmidlgpy3l2wuj33vxkunhxa76 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-e5enhqxmidlgpy3l2wuj33vxkunhxa76
  Stage: 4.78s.  Autoreconf: 0.00s.  Configure: 7.82s.  Build: 5.75s.  Install: 0.24s.  Post-install: 0.03s.  Total: 18.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/berkeley-db-18.1.40-e5enhqxmidlgpy3l2wuj33vxkunhxa76
==> Installing zlib-ng-2.2.3-qadovmf473grbpdxormvj4esnd3mvvib [19/93]
==> No binary for zlib-ng-2.2.3-qadovmf473grbpdxormvj4esnd3mvvib found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2fb245c35082fe9ea7a22b332730f63cf1d42f04d84fe48294207d033cba4dd.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.2.3-qadovmf473grbpdxormvj4esnd3mvvib
  Stage: 0.91s.  Autoreconf: 0.00s.  Configure: 2.38s.  Build: 1.08s.  Install: 0.07s.  Post-install: 0.02s.  Total: 4.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/zlib-ng-2.2.3-qadovmf473grbpdxormvj4esnd3mvvib
==> Installing lz4-1.10.0-c6czwcrreihlz3lmi7ti4ia5bxzmcbai [20/93]
==> No binary for lz4-1.10.0-c6czwcrreihlz3lmi7ti4ia5bxzmcbai found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/53/537512904744b35e232912055ccf8ec66d768639ff3abe5788d90d792ec5f48b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.10.0-c6czwcrreihlz3lmi7ti4ia5bxzmcbai
  Stage: 0.70s.  Edit: 0.00s.  Build: 7.45s.  Install: 0.07s.  Post-install: 0.02s.  Total: 8.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/lz4-1.10.0-c6czwcrreihlz3lmi7ti4ia5bxzmcbai
==> Installing zstd-1.5.6-pzjugtsco3ak5ihrmdl3qhopf4om62wt [21/93]
==> No binary for zstd-1.5.6-pzjugtsco3ak5ihrmdl3qhopf4om62wt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/30/30f35f71c1203369dc979ecde0400ffea93c27391bfd2ac5a9715d2173d92ff7.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-pzjugtsco3ak5ihrmdl3qhopf4om62wt
  Stage: 0.99s.  Edit: 0.00s.  Build: 0.00s.  Install: 15.35s.  Post-install: 0.02s.  Total: 16.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/zstd-1.5.6-pzjugtsco3ak5ihrmdl3qhopf4om62wt
==> Installing xz-5.6.3-cfiymq45wwux3kkmahnpkziwmpjq5gxc [22/93]
==> No binary for xz-5.6.3-cfiymq45wwux3kkmahnpkziwmpjq5gxc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a9/a95a49147b2dbb5487517acc0adcd77f9c2032cf00664eeae352405357d14a6c.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.6.3-cfiymq45wwux3kkmahnpkziwmpjq5gxc
  Stage: 1.11s.  Autoreconf: 0.00s.  Configure: 4.82s.  Build: 2.69s.  Install: 0.72s.  Post-install: 0.04s.  Total: 9.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/xz-5.6.3-cfiymq45wwux3kkmahnpkziwmpjq5gxc
==> Installing libbsd-0.12.2-hu2frpjjmjpmnstyj5gojfaysm5iejaj [23/93]
==> No binary for libbsd-0.12.2-hu2frpjjmjpmnstyj5gojfaysm5iejaj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b88cc9163d0c652aaf39a99991d974ddba1c3a9711db8f1b5838af2a14731014.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-hu2frpjjmjpmnstyj5gojfaysm5iejaj
  Stage: 0.64s.  Autoreconf: 0.00s.  Configure: 3.84s.  Build: 1.07s.  Install: 0.19s.  Post-install: 0.04s.  Total: 5.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/libbsd-0.12.2-hu2frpjjmjpmnstyj5gojfaysm5iejaj
==> Installing libpciaccess-0.17-52scqno3y7skxwk5swhd5dczorzvjp6k [24/93]
==> No binary for libpciaccess-0.17-52scqno3y7skxwk5swhd5dczorzvjp6k found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-52scqno3y7skxwk5swhd5dczorzvjp6k
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 2.57s.  Build: 0.71s.  Install: 0.11s.  Post-install: 0.01s.  Total: 4.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/libpciaccess-0.17-52scqno3y7skxwk5swhd5dczorzvjp6k
==> Installing ncurses-6.5-vjvgwjcn5sdbs6poqwrrfdvw52v6wdl3 [25/93]
==> No binary for ncurses-6.5-vjvgwjcn5sdbs6poqwrrfdvw52v6wdl3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/13/136d91bc269a9a5785e5f9e980bc76ab57428f604ce3e5a5a90cebc767971cc6.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-vjvgwjcn5sdbs6poqwrrfdvw52v6wdl3
  Stage: 1.17s.  Autoreconf: 0.00s.  Configure: 20.06s.  Build: 14.24s.  Install: 3.76s.  Post-install: 0.36s.  Total: 39.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/ncurses-6.5-vjvgwjcn5sdbs6poqwrrfdvw52v6wdl3
==> Installing util-linux-uuid-2.40.4-5jm52opr3aa6yfp24nfun6rdxkatokfl [26/93]
==> No binary for util-linux-uuid-2.40.4-5jm52opr3aa6yfp24nfun6rdxkatokfl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5b/5b3b1435c02ba201ebaa5066bb391965a614b61721155dfb7f7b6569e95b0627.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.4-5jm52opr3aa6yfp24nfun6rdxkatokfl
  Stage: 3.46s.  Autoreconf: 0.00s.  Configure: 9.78s.  Build: 0.57s.  Install: 0.27s.  Post-install: 0.04s.  Total: 14.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/util-linux-uuid-2.40.4-5jm52opr3aa6yfp24nfun6rdxkatokfl
==> Installing diffutils-3.10-cw3cr5y2ijk5ryttgctnjqcfhtxybpwb [27/93]
==> No binary for diffutils-3.10-cw3cr5y2ijk5ryttgctnjqcfhtxybpwb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/90/90e5e93cc724e4ebe12ede80df1634063c7a855692685919bfe60b556c9bd09e.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-cw3cr5y2ijk5ryttgctnjqcfhtxybpwb
  Stage: 0.99s.  Autoreconf: 0.00s.  Configure: 18.02s.  Build: 1.45s.  Install: 0.34s.  Post-install: 0.03s.  Total: 20.87s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/diffutils-3.10-cw3cr5y2ijk5ryttgctnjqcfhtxybpwb
==> Installing pigz-2.8-umzwx365rvlrxduuugbicd4mjapvxj65 [28/93]
==> No binary for pigz-2.8-umzwx365rvlrxduuugbicd4mjapvxj65 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2f/2f7f6a6986996d21cb8658535fff95f1c7107ddce22b5324f4b41890e2904706.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-umzwx365rvlrxduuugbicd4mjapvxj65
  Stage: 0.57s.  Edit: 0.00s.  Build: 1.30s.  Install: 0.00s.  Post-install: 0.01s.  Total: 1.91s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/pigz-2.8-umzwx365rvlrxduuugbicd4mjapvxj65
==> Installing swig-4.1.1-im63ad43zshjvidmpbz5qaxh5krtrhbd [29/93]
==> No binary for swig-4.1.1-im63ad43zshjvidmpbz5qaxh5krtrhbd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-im63ad43zshjvidmpbz5qaxh5krtrhbd
  Stage: 1.90s.  Autoreconf: 0.00s.  Configure: 3.78s.  Build: 3.65s.  Install: 1.83s.  Post-install: 0.11s.  Total: 11.31s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/swig-4.1.1-im63ad43zshjvidmpbz5qaxh5krtrhbd
==> Installing libxml2-2.13.5-qcstlchif25vdg5zkqrtazjhn362osi3 [30/93]
==> No binary for libxml2-2.13.5-qcstlchif25vdg5zkqrtazjhn362osi3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74fc163217a3964257d3be39af943e08861263c4231f9ef5b496b6f6d4c7b2b6.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-qcstlchif25vdg5zkqrtazjhn362osi3/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.13.5-qcstlchif25vdg5zkqrtazjhn362osi3/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.13.5-qcstlchif25vdg5zkqrtazjhn362osi3
  Stage: 2.01s.  Autoreconf: 0.00s.  Configure: 2.33s.  Build: 5.53s.  Install: 0.19s.  Post-install: 0.04s.  Total: 10.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/libxml2-2.13.5-qcstlchif25vdg5zkqrtazjhn362osi3
==> Installing expat-2.7.0-ti6fks532esklrvavmek4vrxoxk6kz27 [31/93]
==> No binary for expat-2.7.0-ti6fks532esklrvavmek4vrxoxk6kz27 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/10/10f3e94896cd7f44de566cafa2e0e1f35e8df06d119b38d117c0e72d74a4b4b7.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.7.0-ti6fks532esklrvavmek4vrxoxk6kz27
  Stage: 0.69s.  Autoreconf: 0.00s.  Configure: 2.89s.  Build: 3.69s.  Install: 0.16s.  Post-install: 0.02s.  Total: 7.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/expat-2.7.0-ti6fks532esklrvavmek4vrxoxk6kz27
==> Installing readline-8.2-6molb7iygronjkwbbxng2r67hvv3mzoy [32/93]
==> No binary for readline-8.2-6molb7iygronjkwbbxng2r67hvv3mzoy found: installing from source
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
==> readline: Successfully installed readline-8.2-6molb7iygronjkwbbxng2r67hvv3mzoy
  Stage: 5.19s.  Autoreconf: 0.00s.  Configure: 3.43s.  Build: 1.18s.  Install: 0.09s.  Post-install: 0.02s.  Total: 9.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/readline-8.2-6molb7iygronjkwbbxng2r67hvv3mzoy
==> Installing libedit-3.1-20240808-3ebaoxpbin4geocxw4psvgfcjlveqh6z [33/93]
==> No binary for libedit-3.1-20240808-3ebaoxpbin4geocxw4psvgfcjlveqh6z found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5f0573349d77c4a48967191cdd6634dd7aa5f6398c6a57fe037cc02696d6099f.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20240808-3ebaoxpbin4geocxw4psvgfcjlveqh6z
  Stage: 0.65s.  Autoreconf: 0.00s.  Configure: 3.22s.  Build: 1.72s.  Install: 0.14s.  Post-install: 0.02s.  Total: 5.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/libedit-3.1-20240808-3ebaoxpbin4geocxw4psvgfcjlveqh6z
==> Installing m4-1.4.19-mo4p6wpnbzo4n47pfeuvgmiu4ji52kcu [34/93]
==> No binary for m4-1.4.19-mo4p6wpnbzo4n47pfeuvgmiu4ji52kcu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-mo4p6wpnbzo4n47pfeuvgmiu4ji52kcu
  Stage: 0.83s.  Autoreconf: 0.00s.  Configure: 21.88s.  Build: 3.25s.  Install: 0.38s.  Post-install: 0.03s.  Total: 26.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/m4-1.4.19-mo4p6wpnbzo4n47pfeuvgmiu4ji52kcu
==> Installing bzip2-1.0.8-veo5zzcdtj6vh2ez33hxpyfcuibi4vyf [35/93]
==> No binary for bzip2-1.0.8-veo5zzcdtj6vh2ez33hxpyfcuibi4vyf found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-veo5zzcdtj6vh2ez33hxpyfcuibi4vyf
  Stage: 0.57s.  Install: 1.76s.  Post-install: 0.02s.  Total: 2.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/bzip2-1.0.8-veo5zzcdtj6vh2ez33hxpyfcuibi4vyf
==> Installing nghttp2-1.65.0-uqs7gzb7fcc2ko4imruf6eqwfsluipef [36/93]
==> No binary for nghttp2-1.65.0-uqs7gzb7fcc2ko4imruf6eqwfsluipef found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8c/8ca4f2a77ba7aac20aca3e3517a2c96cfcf7c6b064ab7d4a0809e7e4e9eb9914.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.65.0-uqs7gzb7fcc2ko4imruf6eqwfsluipef
  Stage: 0.98s.  Autoreconf: 0.00s.  Configure: 6.09s.  Build: 2.47s.  Install: 0.18s.  Post-install: 0.02s.  Total: 9.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/nghttp2-1.65.0-uqs7gzb7fcc2ko4imruf6eqwfsluipef
==> Installing hwloc-2.11.1-2rxwb5rdjduqijw7cjvdjeugymhhpvpz [37/93]
==> No binary for hwloc-2.11.1-2rxwb5rdjduqijw7cjvdjeugymhhpvpz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9f/9f320925cfd0daeaf3a3d724c93e127ecac63750c623654dca0298504aac4c2c.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.11.1-2rxwb5rdjduqijw7cjvdjeugymhhpvpz
  Stage: 1.44s.  Autoreconf: 0.00s.  Configure: 7.41s.  Build: 5.87s.  Install: 0.45s.  Post-install: 0.14s.  Total: 15.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/hwloc-2.11.1-2rxwb5rdjduqijw7cjvdjeugymhhpvpz
==> Installing sqlite-3.46.0-yxouadfjerw6j2frly4e6h6xlhr6ok5n [38/93]
==> No binary for sqlite-3.46.0-yxouadfjerw6j2frly4e6h6xlhr6ok5n found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f8e6a7b335273748816f9b3b62bbdc372a889de8782d7f048c653a447417a7d.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.46.0-yxouadfjerw6j2frly4e6h6xlhr6ok5n
  Stage: 11.14s.  Autoreconf: 0.00s.  Configure: 2.05s.  Build: 1m 6.12s.  Install: 0.13s.  Post-install: 0.04s.  Total: 1m 19.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/sqlite-3.46.0-yxouadfjerw6j2frly4e6h6xlhr6ok5n
==> Installing gdbm-1.23-mvvxewjfhigt4i7tctuxhl6hf3624glz [39/93]
==> No binary for gdbm-1.23-mvvxewjfhigt4i7tctuxhl6hf3624glz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-mvvxewjfhigt4i7tctuxhl6hf3624glz
  Stage: 0.82s.  Autoreconf: 0.00s.  Configure: 2.73s.  Build: 1.67s.  Install: 0.38s.  Post-install: 0.03s.  Total: 5.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/gdbm-1.23-mvvxewjfhigt4i7tctuxhl6hf3624glz
==> Installing bison-3.8.2-35prixrnoaf3dwks6vjmcsxvajejalah [40/93]
==> No binary for bison-3.8.2-35prixrnoaf3dwks6vjmcsxvajejalah found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-35prixrnoaf3dwks6vjmcsxvajejalah
  Stage: 1.26s.  Autoreconf: 0.00s.  Configure: 17.21s.  Build: 1.67s.  Install: 0.62s.  Post-install: 0.10s.  Total: 20.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/bison-3.8.2-35prixrnoaf3dwks6vjmcsxvajejalah
==> Installing tar-1.35-4mzmttt46qnloo4dwwhzb7yyaoztmdz2 [41/93]
==> No binary for tar-1.35-4mzmttt46qnloo4dwwhzb7yyaoztmdz2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/14/14d55e32063ea9526e057fbf35fcabd53378e769787eff7919c3755b02d2b57e.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.35-4mzmttt46qnloo4dwwhzb7yyaoztmdz2
  Stage: 1.30s.  Autoreconf: 0.00s.  Configure: 21.23s.  Build: 2.31s.  Install: 0.30s.  Post-install: 0.07s.  Total: 25.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/tar-1.35-4mzmttt46qnloo4dwwhzb7yyaoztmdz2
==> Installing perl-5.40.0-wammkz23wx3537vhu5nazn5vh3epablz [42/93]
==> No binary for perl-5.40.0-wammkz23wx3537vhu5nazn5vh3epablz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c7/c740348f357396327a9795d3e8323bafd0fe8a5c7835fc1cbaba0cc8dfe7161f.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-wammkz23wx3537vhu5nazn5vh3epablz/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.40.0-wammkz23wx3537vhu5nazn5vh3epablz/spack-src/cpanm/cpanm
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.40.0-wammkz23wx3537vhu5nazn5vh3epablz
  Stage: 4.17s.  Configure: 33.80s.  Build: 25.82s.  Install: 15.60s.  Post-install: 0.43s.  Total: 1m 19.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/perl-5.40.0-wammkz23wx3537vhu5nazn5vh3epablz
==> Installing gettext-0.23.1-zyk7khos5ond3ue3e3o55hbuzdlhcoft [43/93]
==> No binary for gettext-0.23.1-zyk7khos5ond3ue3e3o55hbuzdlhcoft found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c1/c1f97a72a7385b7e71dd07b5fea6cdaf12c9b88b564976b23bd8c11857af2970.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.23.1-zyk7khos5ond3ue3e3o55hbuzdlhcoft
  Stage: 2.51s.  Autoreconf: 0.00s.  Configure: 1m 20.53s.  Build: 1m 20.22s.  Install: 7.67s.  Post-install: 0.31s.  Total: 2m 51.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/gettext-0.23.1-zyk7khos5ond3ue3e3o55hbuzdlhcoft
==> Installing libxcrypt-4.4.38-z4lbihggekkxkgstrmzdt2skebel4eyz [44/93]
==> No binary for libxcrypt-4.4.38-z4lbihggekkxkgstrmzdt2skebel4eyz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/80/80304b9c306ea799327f01d9a7549bdb28317789182631f1b54f4511b4206dd6.tar.xz
==> No patches needed for libxcrypt
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.38-z4lbihggekkxkgstrmzdt2skebel4eyz
  Stage: 0.66s.  Autoreconf: 0.00s.  Configure: 3.06s.  Build: 1.63s.  Install: 0.13s.  Post-install: 0.02s.  Total: 5.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/libxcrypt-4.4.38-z4lbihggekkxkgstrmzdt2skebel4eyz
==> Installing openssl-3.4.1-zti4jjs65j2mcu3w3ezshf22vztwhk6y [45/93]
==> No binary for openssl-3.4.1-zti4jjs65j2mcu3w3ezshf22vztwhk6y found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/00/002a2d6b30b58bf4bea46c43bdd96365aaf8daa6c428782aa4feee06da197df3.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.4.1-zti4jjs65j2mcu3w3ezshf22vztwhk6y
  Stage: 3.28s.  Install: 34.23s.  Post-install: 0.06s.  Total: 37.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/openssl-3.4.1-zti4jjs65j2mcu3w3ezshf22vztwhk6y
==> Installing autoconf-2.72-otlsuye7ynkhccxthvlruzygyghwoiqu [46/93]
==> No binary for autoconf-2.72-otlsuye7ynkhccxthvlruzygyghwoiqu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/af/afb181a76e1ee72832f6581c0eddf8df032b83e2e0239ef79ebedc4467d92d6e.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-otlsuye7ynkhccxthvlruzygyghwoiqu
  Stage: 0.98s.  Autoreconf: 0.00s.  Configure: 1.16s.  Build: 0.13s.  Install: 0.06s.  Post-install: 0.03s.  Total: 2.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/autoconf-2.72-otlsuye7ynkhccxthvlruzygyghwoiqu
==> Installing findutils-4.10.0-p3wndikuzojs4ygsmtylnypoigtml5gd [47/93]
==> No binary for findutils-4.10.0-p3wndikuzojs4ygsmtylnypoigtml5gd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/13/1387e0b67ff247d2abde998f90dfbf70c1491391a59ddfecb8ae698789f0a4f5.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.10.0-p3wndikuzojs4ygsmtylnypoigtml5gd
  Stage: 1.06s.  Autoreconf: 0.00s.  Configure: 25.88s.  Build: 2.78s.  Install: 0.77s.  Post-install: 0.04s.  Total: 30.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/findutils-4.10.0-p3wndikuzojs4ygsmtylnypoigtml5gd
==> Installing python-3.13.2-7ugbipaud2ihr2boss3denrkn7hs4k4n [48/93]
==> No binary for python-3.13.2-7ugbipaud2ihr2boss3denrkn7hs4k4n found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b8d79530e3b7c96a5cb2d40d431ddb512af4a563e863728d8713039aa50203f9.tgz
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.13.2-7ugbipaud2ihr2boss3denrkn7hs4k4n
  Stage: 4.57s.  Configure: 18.14s.  Build: 15.42s.  Install: 3.81s.  Post-install: 1.22s.  Total: 43.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/python-3.13.2-7ugbipaud2ihr2boss3denrkn7hs4k4n
==> Installing libevent-2.1.12-uo5qivccsaxlcyxo7pzkx6nwjv7cguxv [49/93]
==> No binary for libevent-2.1.12-uo5qivccsaxlcyxo7pzkx6nwjv7cguxv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-uo5qivccsaxlcyxo7pzkx6nwjv7cguxv
  Stage: 0.69s.  Autoreconf: 0.00s.  Configure: 6.39s.  Build: 3.24s.  Install: 0.32s.  Post-install: 0.03s.  Total: 10.72s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/libevent-2.1.12-uo5qivccsaxlcyxo7pzkx6nwjv7cguxv
==> Installing curl-8.11.1-vpci7qaq2lw2bvm327dr4ojegvfkra6h [50/93]
==> No binary for curl-8.11.1-vpci7qaq2lw2bvm327dr4ojegvfkra6h found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e9/e9773ad1dfa21aedbfe8e1ef24c9478fa780b1b3d4f763c98dd04629b5e43485.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.11.1-vpci7qaq2lw2bvm327dr4ojegvfkra6h
  Stage: 1.54s.  Autoreconf: 0.00s.  Configure: 11.18s.  Build: 5.29s.  Install: 0.37s.  Post-install: 0.02s.  Total: 18.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/curl-8.11.1-vpci7qaq2lw2bvm327dr4ojegvfkra6h
==> Installing automake-1.16.5-hxjc46trskcvpc2t6kad2m4z6hyujjtu [51/93]
==> No binary for automake-1.16.5-hxjc46trskcvpc2t6kad2m4z6hyujjtu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-hxjc46trskcvpc2t6kad2m4z6hyujjtu
  Stage: 0.96s.  Autoreconf: 0.00s.  Configure: 1.18s.  Build: 0.23s.  Install: 0.09s.  Post-install: 0.04s.  Total: 2.54s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/automake-1.16.5-hxjc46trskcvpc2t6kad2m4z6hyujjtu
==> Installing krb5-1.21.3-sm4sxgzpydgxwd6flf6fxjckmm5zakfn [52/93]
==> No binary for krb5-1.21.3-sm4sxgzpydgxwd6flf6fxjckmm5zakfn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b7/b7a4cd5ead67fb08b980b21abd150ff7217e85ea320c9ed0c6dadd304840ad35.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.3-sm4sxgzpydgxwd6flf6fxjckmm5zakfn
  Stage: 1.91s.  Autoreconf: 0.00s.  Configure: 8.23s.  Build: 10.73s.  Install: 0.60s.  Post-install: 0.05s.  Total: 21.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/krb5-1.21.3-sm4sxgzpydgxwd6flf6fxjckmm5zakfn
==> Installing libtool-2.4.7-wz2psfje4hwkg5fdzh7hegwdtdihi6ah [53/93]
==> No binary for libtool-2.4.7-wz2psfje4hwkg5fdzh7hegwdtdihi6ah found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-wz2psfje4hwkg5fdzh7hegwdtdihi6ah
  Stage: 0.91s.  Autoreconf: 0.00s.  Configure: 3.01s.  Build: 0.99s.  Install: 0.22s.  Post-install: 0.03s.  Total: 5.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/libtool-2.4.7-wz2psfje4hwkg5fdzh7hegwdtdihi6ah
==> Installing esp-126-vff5uagfob4oumu73bd2fczt7kprghw5 [54/93]
==> No binary for esp-126-vff5uagfob4oumu73bd2fczt7kprghw5 found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP126-linux-x86_64.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-126-vff5uagfob4oumu73bd2fczt7kprghw5
  Stage: 1m 30.99s.  Install: 0.41s.  Post-install: 0.99s.  Total: 1m 32.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/esp-126-vff5uagfob4oumu73bd2fczt7kprghw5
==> Installing python-venv-1.0-yghbwapbfccc3tixbxpz6ehnuhwnv7rp [55/93]
==> No binary for python-venv-1.0-yghbwapbfccc3tixbxpz6ehnuhwnv7rp found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-yghbwapbfccc3tixbxpz6ehnuhwnv7rp
  Stage: 0.00s.  Install: 0.03s.  Post-install: 0.02s.  Total: 0.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/python-venv-1.0-yghbwapbfccc3tixbxpz6ehnuhwnv7rp
==> Installing re2c-3.1-ijxkxdmqrnqihqkkpqoaw7y6s2tu674s [56/93]
==> No binary for re2c-3.1-ijxkxdmqrnqihqkkpqoaw7y6s2tu674s found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0ac299ad359e3f512b06a99397d025cfff81d3be34464ded0656f8a96676c029.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'autoreconf'
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-3.1-ijxkxdmqrnqihqkkpqoaw7y6s2tu674s
  Stage: 0.88s.  Autoreconf: 0.00s.  Configure: 2.44s.  Build: 15.16s.  Install: 0.22s.  Post-install: 0.11s.  Total: 18.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/re2c-3.1-ijxkxdmqrnqihqkkpqoaw7y6s2tu674s
==> Installing pmix-5.0.5-tkurpvf4heq5uvbiobnlx7jtr44muofe [57/93]
==> No binary for pmix-5.0.5-tkurpvf4heq5uvbiobnlx7jtr44muofe found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a1/a12e148c8ec4b032593a2c465a762e93c43ad715f3ceb9fbc038525613b0c70d.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.5-tkurpvf4heq5uvbiobnlx7jtr44muofe
  Stage: 2.65s.  Autoreconf: 0.00s.  Configure: 12.63s.  Build: 42.20s.  Install: 1.78s.  Post-install: 0.09s.  Total: 59.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/pmix-5.0.5-tkurpvf4heq5uvbiobnlx7jtr44muofe
==> Installing cmake-3.31.6-uv4ie6xbtqi3movwixoxm3pyy44gaags [58/93]
==> No binary for cmake-3.31.6-uv4ie6xbtqi3movwixoxm3pyy44gaags found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/65/653427f0f5014750aafff22727fb2aa60c6c732ca91808cfb78ce22ddd9e55f0.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.31.6-uv4ie6xbtqi3movwixoxm3pyy44gaags
  Stage: 2.45s.  Bootstrap: 42.55s.  Build: 1m 51.79s.  Install: 2.22s.  Post-install: 1.89s.  Total: 2m 40.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/cmake-3.31.6-uv4ie6xbtqi3movwixoxm3pyy44gaags
==> Installing openssh-9.9p1-fjtnteqshon7d7obqt7xx5vfzdctpic7 [59/93]
==> No binary for openssh-9.9p1-fjtnteqshon7d7obqt7xx5vfzdctpic7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b3/b343fbcdbff87f15b1986e6e15d6d4fc9a7d36066be6b7fb507087ba8f966c02.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.9p1-fjtnteqshon7d7obqt7xx5vfzdctpic7
  Stage: 0.91s.  Autoreconf: 0.00s.  Configure: 21.48s.  Build: 3.27s.  Install: 0.20s.  Post-install: 0.04s.  Total: 25.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/openssh-9.9p1-fjtnteqshon7d7obqt7xx5vfzdctpic7
==> Installing numactl-2.0.18-dgaexz4hn2et5nthmuaqpuw7vdkccz6e [60/93]
==> No binary for numactl-2.0.18-dgaexz4hn2et5nthmuaqpuw7vdkccz6e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8c/8cd6c13f3096e9c2293c1d732f56e2aa37a7ada1a98deed3fac7bd6da1aaaaf6.tar.gz
==> No patches needed for numactl
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.18-dgaexz4hn2et5nthmuaqpuw7vdkccz6e
  Stage: 0.54s.  Autoreconf: 3.17s.  Configure: 1.79s.  Build: 1.30s.  Install: 0.17s.  Post-install: 0.03s.  Total: 7.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/numactl-2.0.18-dgaexz4hn2et5nthmuaqpuw7vdkccz6e
==> Installing py-pip-24.3.1-qv5octf25thdeefplagjniqzh3emvvnr [61/93]
==> No binary for py-pip-24.3.1-qv5octf25thdeefplagjniqzh3emvvnr found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/37/3790624780082365f47549d032f3770eeb2b1e8bd1f7b2e02dace1afa361b4ed.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-24.3.1-qv5octf25thdeefplagjniqzh3emvvnr
  Stage: 0.88s.  Install: 1.85s.  Post-install: 0.14s.  Total: 2.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/py-pip-24.3.1-qv5octf25thdeefplagjniqzh3emvvnr
==> Installing ninja-1.12.1-nteqzw2bjqx66okeouhz4pyuidc5cvrz [62/93]
==> No binary for ninja-1.12.1-nteqzw2bjqx66okeouhz4pyuidc5cvrz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/82/821bdff48a3f683bc4bb3b6f0b5fe7b2d647cf65d52aeb63328c91a6c6df285a.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/93/93f4bb3234c3af04e2454c6f0ef2eca3107edd4537a70151ea66f1a1d4c22dad
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-googletest-nteqzw2bjqx66okeouhz4pyuidc5cvrz/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-ninja-1.12.1-nteqzw2bjqx66okeouhz4pyuidc5cvrz/spack-src/gtest
==> Applied patch https://github.com/ninja-build/ninja/commit/f14a949534d673f847c407644441c8f37e130ce9.patch?full_index=1
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.1-nteqzw2bjqx66okeouhz4pyuidc5cvrz
  Stage: 1.54s.  Configure: 17.88s.  Install: 0.01s.  Post-install: 0.04s.  Total: 19.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/ninja-1.12.1-nteqzw2bjqx66okeouhz4pyuidc5cvrz
==> Installing netlib-lapack-3.12.1-b25vcoiw6sgmxhk5onpansuybybl3sxp [63/93]
==> No binary for netlib-lapack-3.12.1-b25vcoiw6sgmxhk5onpansuybybl3sxp found: installing from source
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
==> netlib-lapack: Successfully installed netlib-lapack-3.12.1-b25vcoiw6sgmxhk5onpansuybybl3sxp
  Stage: 2.84s.  Cmake: 3.56s.  Build: 1m 12.78s.  Install: 0.77s.  Post-install: 0.09s.  Total: 1m 20.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/netlib-lapack-3.12.1-b25vcoiw6sgmxhk5onpansuybybl3sxp
==> Installing metis-5.1.0-vqc3ievkebfvtutgsvcthemkwbwc6z2n [64/93]
==> No binary for metis-5.1.0-vqc3ievkebfvtutgsvcthemkwbwc6z2n found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-vqc3ievkebfvtutgsvcthemkwbwc6z2n
  Stage: 1.29s.  Cmake: 0.38s.  Build: 1.64s.  Install: 0.08s.  Post-install: 0.03s.  Total: 3.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/metis-5.1.0-vqc3ievkebfvtutgsvcthemkwbwc6z2n
==> Installing libaec-1.0.6-xudp7td75xeihyuefkluamndgwpuomyc [65/93]
==> No binary for libaec-1.0.6-xudp7td75xeihyuefkluamndgwpuomyc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-xudp7td75xeihyuefkluamndgwpuomyc
  Stage: 1.03s.  Cmake: 0.29s.  Build: 0.64s.  Install: 0.04s.  Post-install: 0.02s.  Total: 2.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/libaec-1.0.6-xudp7td75xeihyuefkluamndgwpuomyc
==> Installing snappy-1.2.1-22wq5ywsekka4hiujwc3nvec42bw6ovo [66/93]
==> No binary for snappy-1.2.1-22wq5ywsekka4hiujwc3nvec42bw6ovo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/73/736aeb64d86566d2236ddffa2865ee5d7a82d26c9016b36218fcc27ea4f09f86.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.2.1-22wq5ywsekka4hiujwc3nvec42bw6ovo
  Stage: 0.71s.  Cmake: 1.79s.  Build: 1.41s.  Install: 0.02s.  Post-install: 0.02s.  Total: 4.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/snappy-1.2.1-22wq5ywsekka4hiujwc3nvec42bw6ovo
==> Installing googletest-1.15.2-wxxcjctmfgmyh6afck7m36k3cpryahgd [67/93]
==> No binary for googletest-1.15.2-wxxcjctmfgmyh6afck7m36k3cpryahgd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/7b/7b42b4d6ed48810c5362c265a17faebe90dc2373c885e5216439d37927f02926.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.15.2-wxxcjctmfgmyh6afck7m36k3cpryahgd
  Stage: 0.64s.  Cmake: 0.30s.  Build: 12.15s.  Install: 0.05s.  Post-install: 0.03s.  Total: 13.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/googletest-1.15.2-wxxcjctmfgmyh6afck7m36k3cpryahgd
==> Installing jsoncpp-1.9.6-3yh2qy7zduy5tlchlrlffyqts4rvofsn [68/93]
==> No binary for jsoncpp-1.9.6-3yh2qy7zduy5tlchlrlffyqts4rvofsn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f9/f93b6dd7ce796b13d02c108bc9f79812245a82e577581c4c9aabe57075c90ea2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.6-3yh2qy7zduy5tlchlrlffyqts4rvofsn
  Stage: 0.55s.  Cmake: 0.55s.  Build: 2.60s.  Install: 0.04s.  Post-install: 0.04s.  Total: 3.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/jsoncpp-1.9.6-3yh2qy7zduy5tlchlrlffyqts4rvofsn
==> Installing arborx-v1.1-yhebgip6ndpim6aawyp4iauq45xnxk4l [69/93]
==> No binary for arborx-v1.1-yhebgip6ndpim6aawyp4iauq45xnxk4l found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-yhebgip6ndpim6aawyp4iauq45xnxk4l
  Stage: 0.61s.  Cmake: 0.14s.  Build: 0.02s.  Install: 0.02s.  Post-install: 0.02s.  Total: 0.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/arborx-v1.1-yhebgip6ndpim6aawyp4iauq45xnxk4l
==> Installing openmpi-5.0.6-bl4efafh43o4c5n2xjig33jg3if6oyjx [70/93]
==> No binary for openmpi-5.0.6-bl4efafh43o4c5n2xjig33jg3if6oyjx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bd/bd4183fcbc43477c254799b429df1a6e576c042e74a2d2f8b37d537b2ff98157.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.6-bl4efafh43o4c5n2xjig33jg3if6oyjx
  Stage: 8.31s.  Autoreconf: 0.00s.  Configure: 53.21s.  Build: 1m 38.62s.  Install: 9.55s.  Post-install: 0.41s.  Total: 2m 50.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/openmpi-5.0.6-bl4efafh43o4c5n2xjig33jg3if6oyjx
==> Installing py-wheel-0.45.1-rm4l7q3r2tdrkzjp4y7ypsa2t4sgstft [71/93]
==> No binary for py-wheel-0.45.1-rm4l7q3r2tdrkzjp4y7ypsa2t4sgstft found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/70/708e7481cc80179af0e556bbf0cc00b8444c7321e2700b8d8580231d13017248.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.45.1-rm4l7q3r2tdrkzjp4y7ypsa2t4sgstft
  Stage: 0.52s.  Install: 0.36s.  Post-install: 0.03s.  Total: 0.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/py-wheel-0.45.1-rm4l7q3r2tdrkzjp4y7ypsa2t4sgstft
==> Installing py-setuptools-76.0.0-2sbmeehdtrllpai3klvayukru7fsdjm3 [72/93]
==> No binary for py-setuptools-76.0.0-2sbmeehdtrllpai3klvayukru7fsdjm3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/19/199466a166ff664970d0ee145839f5582cb9bca7a0a3a2e795b6a9cb2308e9c6.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-76.0.0-2sbmeehdtrllpai3klvayukru7fsdjm3
  Stage: 0.71s.  Install: 0.94s.  Post-install: 0.14s.  Total: 1.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/py-setuptools-76.0.0-2sbmeehdtrllpai3klvayukru7fsdjm3
==> Installing Tpmumps-3.0.4-4lwxlpmhs353le7xhwomfbnbjp7o4kcy [73/93]
==> No binary for Tpmumps-3.0.4-4lwxlpmhs353le7xhwomfbnbjp7o4kcy found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-4lwxlpmhs353le7xhwomfbnbjp7o4kcy
  Stage: 3.73s.  Autoreconf: 1.32s.  Configure: 2.03s.  Build: 12.55s.  Install: 0.08s.  Post-install: 0.03s.  Total: 19.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/Tpmumps-3.0.4-4lwxlpmhs353le7xhwomfbnbjp7o4kcy
==> Installing c-blosc-1.21.5-5yhwrf4ff73vsqygz5kyfz5bt2sbvnyn [74/93]
==> No binary for c-blosc-1.21.5-5yhwrf4ff73vsqygz5kyfz5bt2sbvnyn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-5yhwrf4ff73vsqygz5kyfz5bt2sbvnyn
  Stage: 0.96s.  Cmake: 0.22s.  Build: 0.76s.  Install: 0.04s.  Post-install: 0.02s.  Total: 2.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/c-blosc-1.21.5-5yhwrf4ff73vsqygz5kyfz5bt2sbvnyn
==> Installing parmetis-4.0.3-5c3aqt5lam6srjaf2vio3c3t77sl4crd [75/93]
==> No binary for parmetis-4.0.3-5c3aqt5lam6srjaf2vio3c3t77sl4crd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-5c3aqt5lam6srjaf2vio3c3t77sl4crd
  Stage: 1.46s.  Cmake: 0.28s.  Build: 1.30s.  Install: 0.06s.  Post-install: 0.03s.  Total: 3.21s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/parmetis-4.0.3-5c3aqt5lam6srjaf2vio3c3t77sl4crd
==> Installing parallel-netcdf-1.14.0-vekudblg2ba64g26mzcykzekdl5qmdri [76/93]
==> No binary for parallel-netcdf-1.14.0-vekudblg2ba64g26mzcykzekdl5qmdri found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/57/575f189fb01c53f93b3d6ae0e506f46e19694807c81af0b9548e947995acf704.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.14.0-vekudblg2ba64g26mzcykzekdl5qmdri
  Stage: 1.02s.  Autoreconf: 0.00s.  Configure: 10.48s.  Build: 33.22s.  Install: 0.51s.  Post-install: 0.05s.  Total: 45.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/parallel-netcdf-1.14.0-vekudblg2ba64g26mzcykzekdl5qmdri
==> Installing hdf5-1.12.2-3qkhw6vthnoy3ravaguouakoqvicjnoc [77/93]
==> No binary for hdf5-1.12.2-3qkhw6vthnoy3ravaguouakoqvicjnoc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/hdf5/find_package_zlib.patch
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-3qkhw6vthnoy3ravaguouakoqvicjnoc
  Stage: 2.56s.  Cmake: 9.28s.  Build: 26.64s.  Install: 0.52s.  Post-install: 0.38s.  Total: 39.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/hdf5-1.12.2-3qkhw6vthnoy3ravaguouakoqvicjnoc
==> Installing py-flit-core-3.10.1-bzvoc7q7kdlzkccjyoziwhpur4s25pjt [78/93]
==> No binary for py-flit-core-3.10.1-bzvoc7q7kdlzkccjyoziwhpur4s25pjt found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/66/66e5b87874a0d6e39691f0e22f09306736b633548670ad3c09ec9db03c5662f7.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.10.1-bzvoc7q7kdlzkccjyoziwhpur4s25pjt
  Stage: 1.41s.  Install: 0.51s.  Post-install: 0.03s.  Total: 2.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/py-flit-core-3.10.1-bzvoc7q7kdlzkccjyoziwhpur4s25pjt
==> Installing meson-1.7.0-bnn6eyyrzltka2qglauw3ozx4rgg52l7 [79/93]
==> No binary for meson-1.7.0-bnn6eyyrzltka2qglauw3ozx4rgg52l7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a6/a6ca46e2a11a0278bb6492ecd4e0520ff441b164ebfdef1e012b11beb848d26e.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.7.0-bnn6eyyrzltka2qglauw3ozx4rgg52l7
  Stage: 1.34s.  Install: 1.59s.  Post-install: 0.09s.  Total: 3.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/meson-1.7.0-bnn6eyyrzltka2qglauw3ozx4rgg52l7
==> Installing py-cython-3.0.11-fsj6d7l74gvwrog6ne4suznd4pkhft2k [80/93]
==> No binary for py-cython-3.0.11-fsj6d7l74gvwrog6ne4suznd4pkhft2k found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/71/7146dd2af8682b4ca61331851e6aebce9fe5158e75300343f80c07ca80b1faff.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.11-fsj6d7l74gvwrog6ne4suznd4pkhft2k
  Stage: 1.01s.  Install: 2m 54.61s.  Post-install: 0.12s.  Total: 2m 55.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/py-cython-3.0.11-fsj6d7l74gvwrog6ne4suznd4pkhft2k
==> Installing ipopt-3.14.5-sbbmwltktdfh2teqopgp4uyj643c2lvb [81/93]
==> No binary for ipopt-3.14.5-sbbmwltktdfh2teqopgp4uyj643c2lvb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-sbbmwltktdfh2teqopgp4uyj643c2lvb
  Stage: 16.06s.  Autoreconf: 0.00s.  Configure: 4.01s.  Build: 1m 32.27s.  Install: 0.44s.  Post-install: 0.04s.  Total: 1m 52.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/ipopt-3.14.5-sbbmwltktdfh2teqopgp4uyj643c2lvb
==> Installing matio-1.5.26-s5eezwml7twbsk3sj3kwj6tfmuk6c6dy [82/93]
==> No binary for matio-1.5.26-s5eezwml7twbsk3sj3kwj6tfmuk6c6dy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-s5eezwml7twbsk3sj3kwj6tfmuk6c6dy
  Stage: 3.21s.  Autoreconf: 0.00s.  Configure: 3.63s.  Build: 17.02s.  Install: 0.12s.  Post-install: 0.04s.  Total: 24.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/matio-1.5.26-s5eezwml7twbsk3sj3kwj6tfmuk6c6dy
==> Installing cgns-4.5.0-pynzbsc6kn27shvsin4ijiwmox7pzqrm [83/93]
==> No binary for cgns-4.5.0-pynzbsc6kn27shvsin4ijiwmox7pzqrm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c7/c72355219318755ba0a8646a8e56ee1c138cf909c1d738d258d2774fa4b529e9.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/cgns/cgns-4.5-tk-private.patch
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.5.0-pynzbsc6kn27shvsin4ijiwmox7pzqrm
  Stage: 0.88s.  Cmake: 1.03s.  Build: 29.48s.  Install: 0.09s.  Post-install: 0.04s.  Total: 31.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/cgns-4.5.0-pynzbsc6kn27shvsin4ijiwmox7pzqrm
==> Installing netcdf-c-4.9.2-n7rbtkjnydpymdpg646xlfjyds2iakvc [84/93]
==> No binary for netcdf-c-4.9.2-n7rbtkjnydpymdpg646xlfjyds2iakvc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-n7rbtkjnydpymdpg646xlfjyds2iakvc
  Stage: 3.58s.  Autoreconf: 0.00s.  Configure: 9.09s.  Build: 12.13s.  Install: 0.60s.  Post-install: 0.05s.  Total: 25.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/netcdf-c-4.9.2-n7rbtkjnydpymdpg646xlfjyds2iakvc
==> Installing py-packaging-24.2-ucuqisgvtb3jpghn4zerqkhuouukzq3e [85/93]
==> No binary for py-packaging-24.2-ucuqisgvtb3jpghn4zerqkhuouukzq3e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c2/c228a6dc5e932d346bc5739379109d49e8853dd8223571c7c5b55260edc0b97f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-24.2-ucuqisgvtb3jpghn4zerqkhuouukzq3e
  Stage: 0.60s.  Install: 0.51s.  Post-install: 0.03s.  Total: 1.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/py-packaging-24.2-ucuqisgvtb3jpghn4zerqkhuouukzq3e
==> Installing trilinos-15.0.0-m5cwbaor7gncfnqtcwazrgtdnwxwbrpu [86/93]
==> No binary for trilinos-15.0.0-m5cwbaor7gncfnqtcwazrgtdnwxwbrpu found: installing from source
==> Error: AttributeError: trilinos@15.0.0/m5cwbaor7gncfnqtcwazrgtdnwxwbrpu has no C, C++, or Fortran compiler

The 'trilinos' package cannot find an attribute while trying to build from sources. This might be due to a change in Spack's package format to support multiple build-systems for a single package. You can fix this by updating the build recipe, and you can also report the issue as a bug. More information at https://spack.readthedocs.io/en/latest/packaging_guide.html#installation-procedure

/projects/NT_Morph/spack/var/spack/repos/plato/packages/trilinos/package.py:486, in flag_handler:
        483                flags.append("-Wl,-undefined,dynamic_lookup")
        484
        485            # Fortran lib (assumes clang is built with gfortran!)
  >>    486            if "+fortran" in spec and spec.compiler.name in ["gcc", "clang", "apple-clang"]:
        487                fc = Executable(self.compiler.fc)
        488                libgfortran = fc(
        489                    "--print-file-name", "libgfortran." + dso_suffix, output=str


==> Warning: Skipping build of platoengine-develop-cgsdwjotckotsamp6gbsq2vygviqobru since trilinos-15.0.0-m5cwbaor7gncfnqtcwazrgtdnwxwbrpu failed
==> Warning: Skipping build of platoanalyze-develop-uld22srmq7fb7r6rb5syi6arq4vof65k since platoengine-develop-cgsdwjotckotsamp6gbsq2vygviqobru failed
==> Warning: Skipping build of morphormtests-main-4dmqrvlafekhvrmos5326xmqsr3ugjse since platoanalyze-develop-uld22srmq7fb7r6rb5syi6arq4vof65k failed
==> Installing py-pyproject-metadata-0.7.1-fnngwb3bwnp3iwq2xq2fv4hfvkrphrer [87/93]
==> No binary for py-pyproject-metadata-0.7.1-fnngwb3bwnp3iwq2xq2fv4hfvkrphrer found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-fnngwb3bwnp3iwq2xq2fv4hfvkrphrer
  Stage: 0.35s.  Install: 0.66s.  Post-install: 0.03s.  Total: 1.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/py-pyproject-metadata-0.7.1-fnngwb3bwnp3iwq2xq2fv4hfvkrphrer
==> Installing py-meson-python-0.16.0-cbizansczw5t42gggalm2wpxc2e6x4sy [88/93]
==> No binary for py-meson-python-0.16.0-cbizansczw5t42gggalm2wpxc2e6x4sy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/90/9068c17e36c89d6c7ff709fffb2a8a9925e8cd0b02629728e5ceaf2ec505cb5f.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.16.0-cbizansczw5t42gggalm2wpxc2e6x4sy
  Stage: 0.51s.  Install: 1.00s.  Post-install: 0.03s.  Total: 1.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/py-meson-python-0.16.0-cbizansczw5t42gggalm2wpxc2e6x4sy
==> Installing py-numpy-2.2.4-qbcelkhoyy2iuzuplfgvicdqdo5fefnk [89/93]
==> No binary for py-numpy-2.2.4-qbcelkhoyy2iuzuplfgvicdqdo5fefnk found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9b/9ba03692a45d3eef66559efe1d1096c4b9b75c0986b5dff5530c378fb8331d4f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-2.2.4-qbcelkhoyy2iuzuplfgvicdqdo5fefnk
  Stage: 3.38s.  Install: 49.75s.  Post-install: 0.23s.  Total: 53.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/py-numpy-2.2.4-qbcelkhoyy2iuzuplfgvicdqdo5fefnk
==> Installing nlopt-2.9.1-ngarsiq2oywhzmhbdc6tpooops6gog5s [90/93]
==> No binary for nlopt-2.9.1-ngarsiq2oywhzmhbdc6tpooops6gog5s found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1e/1e6c33f8cbdc4138d525f3326c231f14ed50d99345561e85285638c49b64ee93.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.9.1-ngarsiq2oywhzmhbdc6tpooops6gog5s
  Stage: 0.91s.  Cmake: 1.56s.  Build: 5.99s.  Install: 0.06s.  Post-install: 0.04s.  Total: 8.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/nlopt-2.9.1-ngarsiq2oywhzmhbdc6tpooops6gog5s
==> Error: morphormtests-main-4dmqrvlafekhvrmos5326xmqsr3ugjse: Package was not installed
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
==> Added 2 new compilers to /projects/NT_Morph/spack.yaml
    gcc@12.3.0
    gcc@11.4.0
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
==> The following compilers have been removed:

    gcc@=12.3.0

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
==> Error: No compiler matches 'gcc@13.2.0'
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
==> Error: No compiler matches 'clang@15.0.7'
+ return 1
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
 -   z4pqn4e  morphormtests@main+analyze_tests+cuda+esp+hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu24.04-cascadelake
 -   rsp2w6g      ^cmake@3.31.6~doc+ncurses+ownlibs~qtgui build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu24.04-cascadelake
[+]  l6t2yis          ^compiler-wrapper@1.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   fwi4hre          ^curl@8.11.1~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu24.04-cascadelake
 -   cciul2p              ^nghttp2@1.65.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   4qgzra6                  ^diffutils@3.10 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   74b2drh              ^openssl@3.4.1~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu24.04-cascadelake
[+]  szkc3fa                  ^ca-certificates-mozilla@2025-02-25 build_system=generic arch=linux-ubuntu24.04-cascadelake
[e]  ilcx3mq          ^gcc@11.4.0~binutils+bootstrap~graphite~nvptx~piclibs~profiled~strip build_system=autotools build_type=RelWithDebInfo languages='c,c++,fortran' arch=linux-ubuntu24.04-cascadelake
 -   lqrtffd          ^gcc-runtime@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
[e]  ysujhdc          ^glibc@2.39 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   humcshs          ^ncurses@6.5~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu24.04-cascadelake
 -   blqnnqm          ^zlib-ng@2.2.3+compat~new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ave5hdd      ^cuda@11.6.2~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   vdhvbuo          ^libxml2@2.13.5~http+pic~python+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   5oshnyx              ^libiconv@1.17 build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   ziyk7su              ^xz@5.6.3~pic build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   4cryzhp      ^esp@126 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   s5i634b          ^python@3.13.2+bz2+ctypes+dbm~debug+libxml2+lzma~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   qwpdzpy              ^bzip2@1.0.8~debug~pic+shared build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   yz4j6fn              ^expat@2.7.0+libbsd build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   lo5j55t                  ^libbsd@0.12.2 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   w46aby7                      ^libmd@1.1.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   olqe5rl              ^gdbm@1.23 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   zn2izhs              ^gettext@0.23.1+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   kfocbmn                  ^tar@1.35 build_system=autotools zip=pigz arch=linux-ubuntu24.04-cascadelake
 -   pysahhb                      ^pigz@2.8 build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   rgvrqf6              ^libffi@3.4.6 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   jnj4sze              ^readline@8.2 build_system=autotools patches=1ea4349,24f587b,3d9885e,5911a5b,622ba38,6c8adf8,758e2ec,79572ee,a177edc,bbf97f1,c7b45ff,e0013d9,e065038 arch=linux-ubuntu24.04-cascadelake
 -   nu44dny              ^sqlite@3.46.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ui5n5um              ^util-linux-uuid@2.40.4 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   rjnzp3n      ^gmake@4.4.1~guile build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   6rxjsuc      ^hdf5@1.12.2~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make patches=f42732a arch=linux-ubuntu24.04-cascadelake
 -   i6idj5f          ^openmpi@5.0.6+atomics~cuda~debug~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~lustre~memchecker~openshmem~romio+rsh~static~two_level_namespace+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu24.04-cascadelake
 -   5trvf3i              ^autoconf@2.72 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   bdsmzmk                  ^m4@1.4.19+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu24.04-cascadelake
 -   j2jjc6d                      ^libsigsegv@2.14 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   4ield5x              ^automake@1.16.5 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   n5aqr25              ^hwloc@2.11.1~cairo+cuda~gl~level_zero~libudev+libxml2~nvml~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   aogjaw4                  ^libpciaccess@0.17 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   zqjoyyi                      ^util-macros@1.20.1 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   rhxilyk              ^libevent@2.1.12+openssl build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   y3dvpie              ^libtool@2.4.7 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   fgjls2d                  ^findutils@4.10.0 build_system=autotools patches=440b954 arch=linux-ubuntu24.04-cascadelake
 -   gua5zov              ^numactl@2.0.18 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   iflsrex              ^openssh@9.9p1+gssapi build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   5yzrb63                  ^krb5@1.21.3+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   lreakxa                      ^bison@3.8.2~color build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ri73w2t                  ^libedit@3.1-20240808 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   3jwzlel                  ^libxcrypt@4.4.38~obsolete_api build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   tqgmzfz              ^perl@5.40.0+cpanm+opcode+open+shared+threads build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   dhn3oin                  ^berkeley-db@18.1.40+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu24.04-cascadelake
 -   jk6brwz              ^pmix@5.0.5~munge~python build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ffs7v3y          ^pkgconf@2.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   zdv2k7w      ^numdiff@5.9.0~gmp~nls build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   hlkfbnc      ^platoanalyze@develop+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz+hex~ipo+meshmap+mpmd~omega-h~openmp+parallel+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu24.04-cascadelake
 -   qalco6r          ^amgx@2.3.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=RelWithDebInfo cuda_arch=86 generator=make arch=linux-ubuntu24.04-cascadelake
 -   qqr2l5e          ^arborx@v1.1~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu24.04-cascadelake
 -   q5hfg3p          ^netlib-lapack@3.12.1~external-blas~ipo+lapacke+pic+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make patches=3059ebf,b1af8b6,e318340 arch=linux-ubuntu24.04-cascadelake
 -   ek4527f          ^trilinos@15.0.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu24.04-cascadelake
 -   xi4gydf              ^cgns@4.5.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make patches=0ecd9e4 arch=linux-ubuntu24.04-cascadelake
 -   xkdzxqx              ^kokkos-nvcc-wrapper@4.5.01 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   epm6upu              ^matio@1.5.26+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   lr6x2di              ^metis@5.1.0~gdb~int64~ipo~no_warning~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu24.04-cascadelake
 -   gyq2rn4              ^netcdf-c@4.9.2+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu24.04-cascadelake
 -   dgrioqt                  ^c-blosc@1.21.5+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   epzaqll                      ^lz4@1.10.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   csgtkdb                      ^snappy@1.2.1~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   iniixk2                  ^libaec@1.0.6~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   a4uflbh                  ^zstd@1.5.6+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   p5mk6xx              ^openblas@0.3.29~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile symbol_suffix=none threads=none arch=linux-ubuntu24.04-cascadelake
 -   x3vrv7g              ^parallel-netcdf@1.14.0~burstbuffer+cxx~examples+fortran+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   yvwyjwk              ^parmetis@4.0.3~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu24.04-cascadelake
 -   fqst7uq              ^zlib@1.3.1+optimize+pic+shared build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   pjcjo55      ^platoengine@develop~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu24.04-cascadelake
 -   ll5dr7c          ^boost@1.87.0~atomic~charconv~chrono~clanglibcpp~cobalt~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~url~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96,e2d37f9 visibility=hidden arch=linux-ubuntu24.04-cascadelake
 -   qauiayf          ^googletest@1.15.2~absl+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=14 generator=make arch=linux-ubuntu24.04-cascadelake
 -   t676d6u          ^ipopt@3.14.5+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   2neesjp              ^Tpmumps@3.0.4+metis build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   7g2ekta          ^jsoncpp@1.9.6~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   crqnv5j          ^nlopt@2.9.1~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   62wmuwp              ^python-venv@1.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   t5jjxtr              ^swig@4.1.1 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   wunaehd                  ^pcre2@10.44~jit+multibyte+pic build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ammsw76          ^py-numpy@2.2.4 build_system=python_pip patches=873745d arch=linux-ubuntu24.04-cascadelake
 -   ofb26bx              ^py-cython@3.0.11 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   p4i535z                  ^py-setuptools@76.0.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   y5e5f5u              ^py-meson-python@0.16.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   6bmhqj2                  ^meson@1.7.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu24.04-cascadelake
 -   ywdyuqd                      ^ninja@1.12.1+re2c build_system=generic patches=93f4bb3 arch=linux-ubuntu24.04-cascadelake
 -   c7g25gg                          ^re2c@3.1 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   hg2xkby                  ^py-packaging@24.2 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   nrysfnv                      ^py-flit-core@3.10.1 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   rdj7hqa                  ^py-pyproject-metadata@0.7.1 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   l56yz5e              ^py-pip@24.3.1 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   ozuqch5              ^py-wheel@0.45.1 build_system=generic arch=linux-ubuntu24.04-cascadelake

==> Updating view at /projects/NT_Morph/.spack-env/view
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
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/compiler-wrapper-1.0-l6t2yiskka7k3jp5ra4nnhz5kg54mxyc
[+] /usr (external gcc-11.4.0-ilcx3mqo6wgf6mzh56is4uig7fmaypza)
[+] /usr (external glibc-2.39-ysujhdc2wnqecvwcyeft4ajinj6ki3bw)
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/ca-certificates-mozilla-2025-02-25-szkc3fai6nnbzfm5imexv6yb636c3pqs
==> Installing gcc-runtime-11.4.0-lqrtffd6tdd7te2qleruuhmqluw6tycf [5/96]
==> No binary for gcc-runtime-11.4.0-lqrtffd6tdd7te2qleruuhmqluw6tycf found: installing from source
==> No patches needed for gcc-runtime
==> gcc-runtime: Executing phase: 'install'
==> gcc-runtime: Successfully installed gcc-runtime-11.4.0-lqrtffd6tdd7te2qleruuhmqluw6tycf
  Stage: 0.00s.  Install: 0.03s.  Post-install: 0.04s.  Total: 0.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/gcc-runtime-11.4.0-lqrtffd6tdd7te2qleruuhmqluw6tycf
==> Installing boost-1.87.0-ll5dr7c7slwbr3xmv2xa5jzt2yk7dpgd [6/96]
==> No binary for boost-1.87.0-ll5dr7c7slwbr3xmv2xa5jzt2yk7dpgd found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/af/af57be25cb4c4f4b413ed692fe378affb4352ea50fbe294a11ef548f4d527d89.tar.bz2
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e2/e2d37f9e35e8e238977de9af32604a8e1c2648d153df1d568935a20216b5c67f
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Applied patch https://github.com/boostorg/context/commit/d11cbccc87da5d6d41c04f3949e18d49c43e62fc.patch?full_index=1
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.87.0-ll5dr7c7slwbr3xmv2xa5jzt2yk7dpgd
  Stage: 15.28s.  Install: 1m 2.38s.  Post-install: 2.18s.  Total: 1m 19.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/boost-1.87.0-ll5dr7c7slwbr3xmv2xa5jzt2yk7dpgd
==> Installing gmake-4.4.1-rjnzp3n752vmypfrm4hs3q5dfhmow77z [7/96]
==> No binary for gmake-4.4.1-rjnzp3n752vmypfrm4hs3q5dfhmow77z found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-rjnzp3n752vmypfrm4hs3q5dfhmow77z
  Stage: 0.05s.  Install: 8.31s.  Post-install: 0.01s.  Total: 8.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/gmake-4.4.1-rjnzp3n752vmypfrm4hs3q5dfhmow77z
==> Installing libiconv-1.17-5oshnyxnzx7pacm5yyotxg5wxwoxxsdt [8/96]
==> No binary for libiconv-1.17-5oshnyxnzx7pacm5yyotxg5wxwoxxsdt found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-5oshnyxnzx7pacm5yyotxg5wxwoxxsdt
  Stage: 0.11s.  Autoreconf: 0.00s.  Configure: 7.77s.  Build: 6.65s.  Install: 0.37s.  Post-install: 0.09s.  Total: 15.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/libiconv-1.17-5oshnyxnzx7pacm5yyotxg5wxwoxxsdt
==> Installing libmd-1.1.0-w46aby7snbdbpql4bjvdenwdw4m5grpf [9/96]
==> No binary for libmd-1.1.0-w46aby7snbdbpql4bjvdenwdw4m5grpf found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/1b/1bd6aa42275313af3141c7cf2e5b964e8b1fd488025caf2f971f43b00776b332.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.1.0-w46aby7snbdbpql4bjvdenwdw4m5grpf
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 2.04s.  Build: 0.73s.  Install: 0.15s.  Post-install: 0.07s.  Total: 3.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/libmd-1.1.0-w46aby7snbdbpql4bjvdenwdw4m5grpf
==> Installing lz4-1.10.0-epzaqll2xjnz7on4dp3iolxbzcgnbf5d [10/96]
==> No binary for lz4-1.10.0-epzaqll2xjnz7on4dp3iolxbzcgnbf5d found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/53/537512904744b35e232912055ccf8ec66d768639ff3abe5788d90d792ec5f48b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.10.0-epzaqll2xjnz7on4dp3iolxbzcgnbf5d
  Stage: 0.01s.  Edit: 0.00s.  Build: 5.83s.  Install: 0.07s.  Post-install: 0.02s.  Total: 5.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/lz4-1.10.0-epzaqll2xjnz7on4dp3iolxbzcgnbf5d
==> Installing libsigsegv-2.14-j2jjc6dxo6qctivcevx5okeqxkx4rrc4 [11/96]
==> No binary for libsigsegv-2.14-j2jjc6dxo6qctivcevx5okeqxkx4rrc4 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-j2jjc6dxo6qctivcevx5okeqxkx4rrc4
  Stage: 0.01s.  Autoreconf: 0.00s.  Configure: 2.47s.  Build: 0.44s.  Install: 0.08s.  Post-install: 0.02s.  Total: 3.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/libsigsegv-2.14-j2jjc6dxo6qctivcevx5okeqxkx4rrc4
==> Installing zlib-1.3.1-fqst7uq7ush7zii7crm2osf6p3us2k5z [12/96]
==> No binary for zlib-1.3.1-fqst7uq7ush7zii7crm2osf6p3us2k5z found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9a/9a93b2b7dfdac77ceba5a558a580e74667dd6fede4585b91eefb60f03b72df23.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-fqst7uq7ush7zii7crm2osf6p3us2k5z
  Stage: 0.03s.  Edit: 0.24s.  Build: 0.43s.  Install: 0.09s.  Post-install: 0.01s.  Total: 0.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/zlib-1.3.1-fqst7uq7ush7zii7crm2osf6p3us2k5z
==> Installing numdiff-5.9.0-zdv2k7wpgrrixytwrbgwewq6sact5l25 [13/96]
==> No binary for numdiff-5.9.0-zdv2k7wpgrrixytwrbgwewq6sact5l25 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-zdv2k7wpgrrixytwrbgwewq6sact5l25
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 2.44s.  Build: 0.12s.  Install: 0.27s.  Post-install: 0.02s.  Total: 2.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/numdiff-5.9.0-zdv2k7wpgrrixytwrbgwewq6sact5l25
==> Installing xz-5.6.3-ziyk7suxto7sx3gp4xu3d6faozdpy77q [14/96]
==> No binary for xz-5.6.3-ziyk7suxto7sx3gp4xu3d6faozdpy77q found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a9/a95a49147b2dbb5487517acc0adcd77f9c2032cf00664eeae352405357d14a6c.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.6.3-ziyk7suxto7sx3gp4xu3d6faozdpy77q
  Stage: 0.21s.  Autoreconf: 0.00s.  Configure: 4.47s.  Build: 2.41s.  Install: 0.74s.  Post-install: 0.04s.  Total: 7.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/xz-5.6.3-ziyk7suxto7sx3gp4xu3d6faozdpy77q
==> Installing pcre2-10.44-wunaehdci3vabtnkvdyy2w5zq53yxvxz [15/96]
==> No binary for pcre2-10.44-wunaehdci3vabtnkvdyy2w5zq53yxvxz found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d3/d34f02e113cf7193a1ebf2770d3ac527088d485d4e047ed10e5d217c6ef5de96.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.44-wunaehdci3vabtnkvdyy2w5zq53yxvxz
  Stage: 0.24s.  Autoreconf: 0.00s.  Configure: 2.23s.  Build: 11.20s.  Install: 0.36s.  Post-install: 0.05s.  Total: 14.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/pcre2-10.44-wunaehdci3vabtnkvdyy2w5zq53yxvxz
==> Installing zstd-1.5.6-a4uflbhfbcb6b26r5f63565mjnjpgifn [16/96]
==> No binary for zstd-1.5.6-a4uflbhfbcb6b26r5f63565mjnjpgifn found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/30/30f35f71c1203369dc979ecde0400ffea93c27391bfd2ac5a9715d2173d92ff7.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-a4uflbhfbcb6b26r5f63565mjnjpgifn
  Stage: 0.05s.  Edit: 0.00s.  Build: 0.00s.  Install: 12.39s.  Post-install: 0.02s.  Total: 12.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/zstd-1.5.6-a4uflbhfbcb6b26r5f63565mjnjpgifn
==> Installing berkeley-db-18.1.40-dhn3oin4xzbsknhj7px4pd4z2ii3ixkw [17/96]
==> No binary for berkeley-db-18.1.40-dhn3oin4xzbsknhj7px4pd4z2ii3ixkw found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-dhn3oin4xzbsknhj7px4pd4z2ii3ixkw
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 7.51s.  Build: 5.13s.  Install: 0.23s.  Post-install: 0.03s.  Total: 13.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/berkeley-db-18.1.40-dhn3oin4xzbsknhj7px4pd4z2ii3ixkw
==> Installing util-macros-1.20.1-zqjoyyilcvkwo4fqchxxw6hpmbkryeq3 [18/96]
==> No binary for util-macros-1.20.1-zqjoyyilcvkwo4fqchxxw6hpmbkryeq3 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0b/0b308f62dce78ac0f4d9de6888234bf170f276b64ac7c96e99779bb4319bcef5.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-zqjoyyilcvkwo4fqchxxw6hpmbkryeq3
  Stage: 0.01s.  Autoreconf: 0.00s.  Configure: 1.16s.  Build: 0.00s.  Install: 0.01s.  Post-install: 0.01s.  Total: 1.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/util-macros-1.20.1-zqjoyyilcvkwo4fqchxxw6hpmbkryeq3
==> Installing zlib-ng-2.2.3-blqnnqmvmm24legvq6xtdjyqdjyyxfgw [19/96]
==> No binary for zlib-ng-2.2.3-blqnnqmvmm24legvq6xtdjyqdjyyxfgw found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2fb245c35082fe9ea7a22b332730f63cf1d42f04d84fe48294207d033cba4dd.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.2.3-blqnnqmvmm24legvq6xtdjyqdjyyxfgw
  Stage: 0.04s.  Autoreconf: 0.00s.  Configure: 1.98s.  Build: 0.89s.  Install: 0.07s.  Post-install: 0.01s.  Total: 3.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/zlib-ng-2.2.3-blqnnqmvmm24legvq6xtdjyqdjyyxfgw
==> Installing openblas-0.3.29-p5mk6xxbty2web2vtbcpxomz5b4fb6tj [20/96]
==> No binary for openblas-0.3.29-p5mk6xxbty2web2vtbcpxomz5b4fb6tj found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/38/38240eee1b29e2bde47ebb5d61160207dc68668a54cac62c076bb5032013b1eb.tar.gz
==> No patches needed for openblas
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.29-p5mk6xxbty2web2vtbcpxomz5b4fb6tj
  Stage: 0.72s.  Edit: 0.00s.  Build: 3m 32.79s.  Install: 1.31s.  Post-install: 0.11s.  Total: 3m 34.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/openblas-0.3.29-p5mk6xxbty2web2vtbcpxomz5b4fb6tj
==> Installing pkgconf-2.3.0-ffs7v3yya3y2ngmbxnzccmpvbuurt46j [21/96]
==> No binary for pkgconf-2.3.0-ffs7v3yya3y2ngmbxnzccmpvbuurt46j found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3a/3a9080ac51d03615e7c1910a0a2a8df08424892b5f13b0628a204d3fcce0ea8b.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.3.0-ffs7v3yya3y2ngmbxnzccmpvbuurt46j
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 1.59s.  Build: 0.80s.  Install: 0.14s.  Post-install: 0.02s.  Total: 2.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/pkgconf-2.3.0-ffs7v3yya3y2ngmbxnzccmpvbuurt46j
==> Installing libffi-3.4.6-rgvrqf6bs7lw3e2jp4hdiq6mksnuox7v [22/96]
==> No binary for libffi-3.4.6-rgvrqf6bs7lw3e2jp4hdiq6mksnuox7v found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b0/b0dea9df23c863a7a50e825440f3ebffabd65df1497108e5d437747843895a4e.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-rgvrqf6bs7lw3e2jp4hdiq6mksnuox7v
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 2.57s.  Build: 0.89s.  Install: 0.15s.  Post-install: 0.02s.  Total: 3.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/libffi-3.4.6-rgvrqf6bs7lw3e2jp4hdiq6mksnuox7v
==> Installing diffutils-3.10-4qgzra6vxghrh53vlhmd6tpsmoaedfzk [23/96]
==> No binary for diffutils-3.10-4qgzra6vxghrh53vlhmd6tpsmoaedfzk found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/90/90e5e93cc724e4ebe12ede80df1634063c7a855692685919bfe60b556c9bd09e.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-4qgzra6vxghrh53vlhmd6tpsmoaedfzk
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 17.39s.  Build: 1.36s.  Install: 0.34s.  Post-install: 0.03s.  Total: 19.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/diffutils-3.10-4qgzra6vxghrh53vlhmd6tpsmoaedfzk
==> Installing libbsd-0.12.2-lo5j55ty3nhpwauw2e7ukrsjh2izbmlm [24/96]
==> No binary for libbsd-0.12.2-lo5j55ty3nhpwauw2e7ukrsjh2izbmlm found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b8/b88cc9163d0c652aaf39a99991d974ddba1c3a9711db8f1b5838af2a14731014.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-lo5j55ty3nhpwauw2e7ukrsjh2izbmlm
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 3.71s.  Build: 1.00s.  Install: 0.19s.  Post-install: 0.05s.  Total: 5.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/libbsd-0.12.2-lo5j55ty3nhpwauw2e7ukrsjh2izbmlm
==> Installing pigz-2.8-pysahhbfmuk44e5hkhcnoq7ujeh5vfbv [25/96]
==> No binary for pigz-2.8-pysahhbfmuk44e5hkhcnoq7ujeh5vfbv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2f/2f7f6a6986996d21cb8658535fff95f1c7107ddce22b5324f4b41890e2904706.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-pysahhbfmuk44e5hkhcnoq7ujeh5vfbv
  Stage: 0.01s.  Edit: 0.00s.  Build: 1.12s.  Install: 0.00s.  Post-install: 0.01s.  Total: 1.17s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/pigz-2.8-pysahhbfmuk44e5hkhcnoq7ujeh5vfbv
==> Installing libpciaccess-0.17-aogjaw4srixmd4as2xayoualz5bmfydj [26/96]
==> No binary for libpciaccess-0.17-aogjaw4srixmd4as2xayoualz5bmfydj found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-aogjaw4srixmd4as2xayoualz5bmfydj
  Stage: 0.01s.  Autoreconf: 0.00s.  Configure: 2.51s.  Build: 0.67s.  Install: 0.11s.  Post-install: 0.02s.  Total: 3.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/libpciaccess-0.17-aogjaw4srixmd4as2xayoualz5bmfydj
==> Installing swig-4.1.1-t5jjxtrjosqqhazfnfuew2hqcfs2ria2 [27/96]
==> No binary for swig-4.1.1-t5jjxtrjosqqhazfnfuew2hqcfs2ria2 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-t5jjxtrjosqqhazfnfuew2hqcfs2ria2
  Stage: 0.18s.  Autoreconf: 0.00s.  Configure: 3.69s.  Build: 3.97s.  Install: 1.85s.  Post-install: 0.12s.  Total: 9.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/swig-4.1.1-t5jjxtrjosqqhazfnfuew2hqcfs2ria2
==> Installing libxml2-2.13.5-vdhvbuoedjund5ofe7afzl4c7dyl66si [28/96]
==> No binary for libxml2-2.13.5-vdhvbuoedjund5ofe7afzl4c7dyl66si found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/74/74fc163217a3964257d3be39af943e08861263c4231f9ef5b496b6f6d4c7b2b6.tar.xz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-vdhvbuoedjund5ofe7afzl4c7dyl66si/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.13.5-vdhvbuoedjund5ofe7afzl4c7dyl66si/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.13.5-vdhvbuoedjund5ofe7afzl4c7dyl66si
  Stage: 0.38s.  Autoreconf: 0.00s.  Configure: 2.24s.  Build: 4.71s.  Install: 0.18s.  Post-install: 0.04s.  Total: 7.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/libxml2-2.13.5-vdhvbuoedjund5ofe7afzl4c7dyl66si
==> Installing ncurses-6.5-humcshsk7e5vqgvqhnci6f5f3vzy2a2v [29/96]
==> No binary for ncurses-6.5-humcshsk7e5vqgvqhnci6f5f3vzy2a2v found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/13/136d91bc269a9a5785e5f9e980bc76ab57428f604ce3e5a5a90cebc767971cc6.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-humcshsk7e5vqgvqhnci6f5f3vzy2a2v
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 19.41s.  Build: 13.06s.  Install: 3.65s.  Post-install: 0.36s.  Total: 36.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/ncurses-6.5-humcshsk7e5vqgvqhnci6f5f3vzy2a2v
==> Installing util-linux-uuid-2.40.4-ui5n5um4u5hx6sirq2n2jjlwgkio77ll [30/96]
==> No binary for util-linux-uuid-2.40.4-ui5n5um4u5hx6sirq2n2jjlwgkio77ll found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5b/5b3b1435c02ba201ebaa5066bb391965a614b61721155dfb7f7b6569e95b0627.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.4-ui5n5um4u5hx6sirq2n2jjlwgkio77ll
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 9.48s.  Build: 0.54s.  Install: 0.26s.  Post-install: 0.04s.  Total: 10.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/util-linux-uuid-2.40.4-ui5n5um4u5hx6sirq2n2jjlwgkio77ll
==> Installing nghttp2-1.65.0-cciul2pctgomvcjymg3tfpacmqj4vjur [31/96]
==> No binary for nghttp2-1.65.0-cciul2pctgomvcjymg3tfpacmqj4vjur found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8c/8ca4f2a77ba7aac20aca3e3517a2c96cfcf7c6b064ab7d4a0809e7e4e9eb9914.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.65.0-cciul2pctgomvcjymg3tfpacmqj4vjur
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 5.84s.  Build: 2.30s.  Install: 0.19s.  Post-install: 0.02s.  Total: 8.45s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/nghttp2-1.65.0-cciul2pctgomvcjymg3tfpacmqj4vjur
==> Installing m4-1.4.19-bdsmzmkcib5qashhjxlriadj4z23rc2k [32/96]
==> No binary for m4-1.4.19-bdsmzmkcib5qashhjxlriadj4z23rc2k found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-bdsmzmkcib5qashhjxlriadj4z23rc2k
  Stage: 0.10s.  Autoreconf: 0.00s.  Configure: 21.05s.  Build: 2.90s.  Install: 0.39s.  Post-install: 0.03s.  Total: 24.51s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/m4-1.4.19-bdsmzmkcib5qashhjxlriadj4z23rc2k
==> Installing bzip2-1.0.8-qwpdzpymhdsfba2rkjw25zhecfthnwie [33/96]
==> No binary for bzip2-1.0.8-qwpdzpymhdsfba2rkjw25zhecfthnwie found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-qwpdzpymhdsfba2rkjw25zhecfthnwie
  Stage: 0.02s.  Install: 1.58s.  Post-install: 0.02s.  Total: 1.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/bzip2-1.0.8-qwpdzpymhdsfba2rkjw25zhecfthnwie
==> Installing expat-2.7.0-yz4j6fnvio2h3u7qzeyjeosiuoxrzeqj [34/96]
==> No binary for expat-2.7.0-yz4j6fnvio2h3u7qzeyjeosiuoxrzeqj found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/10/10f3e94896cd7f44de566cafa2e0e1f35e8df06d119b38d117c0e72d74a4b4b7.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.7.0-yz4j6fnvio2h3u7qzeyjeosiuoxrzeqj
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 2.77s.  Build: 3.63s.  Install: 0.17s.  Post-install: 0.02s.  Total: 6.70s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/expat-2.7.0-yz4j6fnvio2h3u7qzeyjeosiuoxrzeqj
==> Installing cuda-11.6.2-ave5hddwdz7hvfu5q3oaxfuka765b52d [35/96]
==> No binary for cuda-11.6.2-ave5hddwdz7hvfu5q3oaxfuka765b52d found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/99/99b7a73dcc52a52cef4c1fceb4a60c3015ac9b6404082c1677d9efdaba1d4593
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.6.2-ave5hddwdz7hvfu5q3oaxfuka765b52d
  Stage: 7m 35.47s.  Install: 1m 10.63s.  Post-install: 5.68s.  Total: 8m 51.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/cuda-11.6.2-ave5hddwdz7hvfu5q3oaxfuka765b52d
==> Installing libedit-3.1-20240808-ri73w2tpwnr3dxfyaqbi3ecst53kq4o5 [36/96]
==> No binary for libedit-3.1-20240808-ri73w2tpwnr3dxfyaqbi3ecst53kq4o5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5f/5f0573349d77c4a48967191cdd6634dd7aa5f6398c6a57fe037cc02696d6099f.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20240808-ri73w2tpwnr3dxfyaqbi3ecst53kq4o5
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 3.10s.  Build: 1.59s.  Install: 0.15s.  Post-install: 0.02s.  Total: 4.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/libedit-3.1-20240808-ri73w2tpwnr3dxfyaqbi3ecst53kq4o5
==> Installing readline-8.2-jnj4szezqdwdgvhimh4p7vxqa3rzxlrd [37/96]
==> No binary for readline-8.2-jnj4szezqdwdgvhimh4p7vxqa3rzxlrd found: installing from source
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
==> readline: Successfully installed readline-8.2-jnj4szezqdwdgvhimh4p7vxqa3rzxlrd
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 3.30s.  Build: 1.05s.  Install: 0.09s.  Post-install: 0.03s.  Total: 4.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/readline-8.2-jnj4szezqdwdgvhimh4p7vxqa3rzxlrd
==> Installing bison-3.8.2-lreakxazdhfipc6j2jwhnnr4wa5xmrvh [38/96]
==> No binary for bison-3.8.2-lreakxazdhfipc6j2jwhnnr4wa5xmrvh found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-lreakxazdhfipc6j2jwhnnr4wa5xmrvh
  Stage: 0.19s.  Autoreconf: 0.00s.  Configure: 19.02s.  Build: 1.54s.  Install: 0.63s.  Post-install: 0.06s.  Total: 21.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/bison-3.8.2-lreakxazdhfipc6j2jwhnnr4wa5xmrvh
==> Installing tar-1.35-kfocbmnoenl2dm6em2uv2rkly4uhrcti [39/96]
==> No binary for tar-1.35-kfocbmnoenl2dm6em2uv2rkly4uhrcti found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/14/14d55e32063ea9526e057fbf35fcabd53378e769787eff7919c3755b02d2b57e.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.35-kfocbmnoenl2dm6em2uv2rkly4uhrcti
  Stage: 0.11s.  Autoreconf: 0.00s.  Configure: 20.62s.  Build: 2.11s.  Install: 0.30s.  Post-install: 0.02s.  Total: 23.20s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/tar-1.35-kfocbmnoenl2dm6em2uv2rkly4uhrcti
==> Installing hwloc-2.11.1-n5aqr25lbdrw2i2uqdo3gsuol5c4lej7 [40/96]
==> No binary for hwloc-2.11.1-n5aqr25lbdrw2i2uqdo3gsuol5c4lej7 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9f/9f320925cfd0daeaf3a3d724c93e127ecac63750c623654dca0298504aac4c2c.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.11.1-n5aqr25lbdrw2i2uqdo3gsuol5c4lej7
  Stage: 0.11s.  Autoreconf: 0.00s.  Configure: 7.52s.  Build: 5.54s.  Install: 0.46s.  Post-install: 0.09s.  Total: 13.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/hwloc-2.11.1-n5aqr25lbdrw2i2uqdo3gsuol5c4lej7
==> Installing kokkos-nvcc-wrapper-4.5.01-xkdzxqxyka7b4iftsbzzj7mbjuduayb7 [41/96]
==> No binary for kokkos-nvcc-wrapper-4.5.01-xkdzxqxyka7b4iftsbzzj7mbjuduayb7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e0/e0008c89d7f03ebbe31eb3c89d40fe529b4e4072b40331ae6b9d6599f02dff44.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.5.01-xkdzxqxyka7b4iftsbzzj7mbjuduayb7
  Stage: 1.18s.  Install: 0.00s.  Post-install: 0.02s.  Total: 1.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/kokkos-nvcc-wrapper-4.5.01-xkdzxqxyka7b4iftsbzzj7mbjuduayb7
==> Installing gdbm-1.23-olqe5rlscr4idd7yfurxrmbqp2dryxlf [42/96]
==> No binary for gdbm-1.23-olqe5rlscr4idd7yfurxrmbqp2dryxlf found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-olqe5rlscr4idd7yfurxrmbqp2dryxlf
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 2.63s.  Build: 1.56s.  Install: 0.37s.  Post-install: 0.03s.  Total: 4.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/gdbm-1.23-olqe5rlscr4idd7yfurxrmbqp2dryxlf
==> Installing sqlite-3.46.0-nu44dnyxzutyxo5grh5wvvw2urvzng7y [43/96]
==> No binary for sqlite-3.46.0-nu44dnyxzutyxo5grh5wvvw2urvzng7y found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/6f/6f8e6a7b335273748816f9b3b62bbdc372a889de8782d7f048c653a447417a7d.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.46.0-nu44dnyxzutyxo5grh5wvvw2urvzng7y
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 2.02s.  Build: 1m 0.83s.  Install: 0.12s.  Post-install: 0.04s.  Total: 1m 3.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/sqlite-3.46.0-nu44dnyxzutyxo5grh5wvvw2urvzng7y
==> Installing gettext-0.23.1-zn2izhsvvahbu7ldp5yz7gdqym24h7sh [44/96]
==> No binary for gettext-0.23.1-zn2izhsvvahbu7ldp5yz7gdqym24h7sh found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c1/c1f97a72a7385b7e71dd07b5fea6cdaf12c9b88b564976b23bd8c11857af2970.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.23.1-zn2izhsvvahbu7ldp5yz7gdqym24h7sh
  Stage: 0.52s.  Autoreconf: 0.00s.  Configure: 1m 17.29s.  Build: 1m 8.95s.  Install: 7.70s.  Post-install: 0.31s.  Total: 2m 34.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/gettext-0.23.1-zn2izhsvvahbu7ldp5yz7gdqym24h7sh
==> Installing perl-5.40.0-tqgmzfzsetjiughccf4up6icwc4cthmw [45/96]
==> No binary for perl-5.40.0-tqgmzfzsetjiughccf4up6icwc4cthmw found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c7/c740348f357396327a9795d3e8323bafd0fe8a5c7835fc1cbaba0cc8dfe7161f.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-tqgmzfzsetjiughccf4up6icwc4cthmw/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.40.0-tqgmzfzsetjiughccf4up6icwc4cthmw/spack-src/cpanm/cpanm
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.40.0-tqgmzfzsetjiughccf4up6icwc4cthmw
  Stage: 0.50s.  Configure: 32.97s.  Build: 25.07s.  Install: 15.40s.  Post-install: 0.44s.  Total: 1m 14.41s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/perl-5.40.0-tqgmzfzsetjiughccf4up6icwc4cthmw
==> Installing findutils-4.10.0-fgjls2drg7vhmqzkwzkckrcy5ihiizg6 [46/96]
==> No binary for findutils-4.10.0-fgjls2drg7vhmqzkwzkckrcy5ihiizg6 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/13/1387e0b67ff247d2abde998f90dfbf70c1491391a59ddfecb8ae698789f0a4f5.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.10.0-fgjls2drg7vhmqzkwzkckrcy5ihiizg6
  Stage: 0.10s.  Autoreconf: 0.00s.  Configure: 24.98s.  Build: 2.62s.  Install: 0.80s.  Post-install: 0.04s.  Total: 28.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/findutils-4.10.0-fgjls2drg7vhmqzkwzkckrcy5ihiizg6
==> Installing autoconf-2.72-5trvf3irdfcwqli4ug3b4qozzzwtkfpb [47/96]
==> No binary for autoconf-2.72-5trvf3irdfcwqli4ug3b4qozzzwtkfpb found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/af/afb181a76e1ee72832f6581c0eddf8df032b83e2e0239ef79ebedc4467d92d6e.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-5trvf3irdfcwqli4ug3b4qozzzwtkfpb
  Stage: 0.05s.  Autoreconf: 0.00s.  Configure: 1.15s.  Build: 0.13s.  Install: 0.06s.  Post-install: 0.03s.  Total: 1.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/autoconf-2.72-5trvf3irdfcwqli4ug3b4qozzzwtkfpb
==> Installing openssl-3.4.1-74b2drhidz77krrfbtgmab3gxxjyskfl [48/96]
==> No binary for openssl-3.4.1-74b2drhidz77krrfbtgmab3gxxjyskfl found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/00/002a2d6b30b58bf4bea46c43bdd96365aaf8daa6c428782aa4feee06da197df3.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.4.1-74b2drhidz77krrfbtgmab3gxxjyskfl
  Stage: 0.38s.  Install: 32.50s.  Post-install: 0.06s.  Total: 32.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/openssl-3.4.1-74b2drhidz77krrfbtgmab3gxxjyskfl
==> Installing libxcrypt-4.4.38-3jwzlelosioevh6qy5o2s3gqdh6go4g2 [49/96]
==> No binary for libxcrypt-4.4.38-3jwzlelosioevh6qy5o2s3gqdh6go4g2 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/80/80304b9c306ea799327f01d9a7549bdb28317789182631f1b54f4511b4206dd6.tar.xz
==> No patches needed for libxcrypt
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.38-3jwzlelosioevh6qy5o2s3gqdh6go4g2
  Stage: 0.04s.  Autoreconf: 0.00s.  Configure: 2.96s.  Build: 1.50s.  Install: 0.14s.  Post-install: 0.02s.  Total: 4.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/libxcrypt-4.4.38-3jwzlelosioevh6qy5o2s3gqdh6go4g2
==> Installing libtool-2.4.7-y3dvpietj4vcsjwx5einb43xmjsyrvql [50/96]
==> No binary for libtool-2.4.7-y3dvpietj4vcsjwx5einb43xmjsyrvql found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-y3dvpietj4vcsjwx5einb43xmjsyrvql
  Stage: 0.05s.  Autoreconf: 0.00s.  Configure: 2.92s.  Build: 0.91s.  Install: 0.22s.  Post-install: 0.03s.  Total: 4.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/libtool-2.4.7-y3dvpietj4vcsjwx5einb43xmjsyrvql
==> Installing automake-1.16.5-4ield5xh7s2j4q7gahidzeenoif2t377 [51/96]
==> No binary for automake-1.16.5-4ield5xh7s2j4q7gahidzeenoif2t377 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-4ield5xh7s2j4q7gahidzeenoif2t377
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 1.17s.  Build: 0.22s.  Install: 0.09s.  Post-install: 0.04s.  Total: 1.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/automake-1.16.5-4ield5xh7s2j4q7gahidzeenoif2t377
==> Installing python-3.13.2-s5i634bkhgzfpl7t7octz7cqq5z4vo3l [52/96]
==> No binary for python-3.13.2-s5i634bkhgzfpl7t7octz7cqq5z4vo3l found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b8/b8d79530e3b7c96a5cb2d40d431ddb512af4a563e863728d8713039aa50203f9.tgz
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.13.2-s5i634bkhgzfpl7t7octz7cqq5z4vo3l
  Stage: 0.30s.  Configure: 17.75s.  Build: 14.23s.  Install: 3.77s.  Post-install: 1.24s.  Total: 37.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/python-3.13.2-s5i634bkhgzfpl7t7octz7cqq5z4vo3l
==> Installing libevent-2.1.12-rhxilykhgogng4htu67yjdwyb4evoblr [53/96]
==> No binary for libevent-2.1.12-rhxilykhgogng4htu67yjdwyb4evoblr found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-rhxilykhgogng4htu67yjdwyb4evoblr
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 6.03s.  Build: 3.01s.  Install: 0.31s.  Post-install: 0.03s.  Total: 9.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/libevent-2.1.12-rhxilykhgogng4htu67yjdwyb4evoblr
==> Installing krb5-1.21.3-5yzrb63xbu7uuxkaonbw7lakczzx6acf [54/96]
==> No binary for krb5-1.21.3-5yzrb63xbu7uuxkaonbw7lakczzx6acf found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b7/b7a4cd5ead67fb08b980b21abd150ff7217e85ea320c9ed0c6dadd304840ad35.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.3-5yzrb63xbu7uuxkaonbw7lakczzx6acf
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 7.83s.  Build: 10.23s.  Install: 0.60s.  Post-install: 0.05s.  Total: 18.93s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/krb5-1.21.3-5yzrb63xbu7uuxkaonbw7lakczzx6acf
==> Installing curl-8.11.1-fwi4hreme7pmj3erdbq5bwd3gjxjpcsw [55/96]
==> No binary for curl-8.11.1-fwi4hreme7pmj3erdbq5bwd3gjxjpcsw found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e9/e9773ad1dfa21aedbfe8e1ef24c9478fa780b1b3d4f763c98dd04629b5e43485.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.11.1-fwi4hreme7pmj3erdbq5bwd3gjxjpcsw
  Stage: 0.43s.  Autoreconf: 0.00s.  Configure: 10.91s.  Build: 4.95s.  Install: 0.37s.  Post-install: 0.03s.  Total: 16.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/curl-8.11.1-fwi4hreme7pmj3erdbq5bwd3gjxjpcsw
==> Installing numactl-2.0.18-gua5zovv6negnuedhzpal4qg7hjgg72p [56/96]
==> No binary for numactl-2.0.18-gua5zovv6negnuedhzpal4qg7hjgg72p found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8c/8cd6c13f3096e9c2293c1d732f56e2aa37a7ada1a98deed3fac7bd6da1aaaaf6.tar.gz
==> No patches needed for numactl
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.18-gua5zovv6negnuedhzpal4qg7hjgg72p
  Stage: 0.01s.  Autoreconf: 3.17s.  Configure: 1.48s.  Build: 1.17s.  Install: 0.17s.  Post-install: 0.03s.  Total: 6.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/numactl-2.0.18-gua5zovv6negnuedhzpal4qg7hjgg72p
==> Installing re2c-3.1-c7g25gggykylbvrndrge34hvy3ibiebn [57/96]
==> No binary for re2c-3.1-c7g25gggykylbvrndrge34hvy3ibiebn found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0a/0ac299ad359e3f512b06a99397d025cfff81d3be34464ded0656f8a96676c029.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'autoreconf'
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-3.1-c7g25gggykylbvrndrge34hvy3ibiebn
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 2.33s.  Build: 14.29s.  Install: 0.22s.  Post-install: 0.11s.  Total: 17.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/re2c-3.1-c7g25gggykylbvrndrge34hvy3ibiebn
==> Installing python-venv-1.0-62wmuwp2d2w77iyz47wp6sqdqxlkmbko [58/96]
==> No binary for python-venv-1.0-62wmuwp2d2w77iyz47wp6sqdqxlkmbko found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-62wmuwp2d2w77iyz47wp6sqdqxlkmbko
  Stage: 0.00s.  Install: 0.03s.  Post-install: 0.03s.  Total: 0.12s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/python-venv-1.0-62wmuwp2d2w77iyz47wp6sqdqxlkmbko
==> Installing esp-126-4cryzhpccjvbizf37ttxxgypif3spfrw [59/96]
==> No binary for esp-126-4cryzhpccjvbizf37ttxxgypif3spfrw found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/14/14fa4c5579571976de4c88ca3327299fd6c163bb0cc37cfcedb7ad25f57b774d.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-126-4cryzhpccjvbizf37ttxxgypif3spfrw
  Stage: 11.08s.  Install: 0.41s.  Post-install: 0.99s.  Total: 12.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/esp-126-4cryzhpccjvbizf37ttxxgypif3spfrw
==> Installing pmix-5.0.5-jk6brwzv6qudyc2f3s3ix4di7e5gjnqi [60/96]
==> No binary for pmix-5.0.5-jk6brwzv6qudyc2f3s3ix4di7e5gjnqi found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a1/a12e148c8ec4b032593a2c465a762e93c43ad715f3ceb9fbc038525613b0c70d.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.5-jk6brwzv6qudyc2f3s3ix4di7e5gjnqi
  Stage: 0.81s.  Autoreconf: 0.00s.  Configure: 12.12s.  Build: 39.69s.  Install: 1.81s.  Post-install: 0.09s.  Total: 54.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/pmix-5.0.5-jk6brwzv6qudyc2f3s3ix4di7e5gjnqi
==> Installing openssh-9.9p1-iflsrexcal7fwyxtnchkwcbq6xi3enlo [61/96]
==> No binary for openssh-9.9p1-iflsrexcal7fwyxtnchkwcbq6xi3enlo found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b3/b343fbcdbff87f15b1986e6e15d6d4fc9a7d36066be6b7fb507087ba8f966c02.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.9p1-iflsrexcal7fwyxtnchkwcbq6xi3enlo
  Stage: 0.06s.  Autoreconf: 0.00s.  Configure: 20.42s.  Build: 2.99s.  Install: 0.21s.  Post-install: 0.04s.  Total: 23.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/openssh-9.9p1-iflsrexcal7fwyxtnchkwcbq6xi3enlo
==> Installing cmake-3.31.6-rsp2w6gphjcnc7ww22qdszwovtqseqbl [62/96]
==> No binary for cmake-3.31.6-rsp2w6gphjcnc7ww22qdszwovtqseqbl found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/65/653427f0f5014750aafff22727fb2aa60c6c732ca91808cfb78ce22ddd9e55f0.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.31.6-rsp2w6gphjcnc7ww22qdszwovtqseqbl
  Stage: 0.42s.  Bootstrap: 42.80s.  Build: 1m 50.81s.  Install: 2.27s.  Post-install: 1.96s.  Total: 2m 38.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/cmake-3.31.6-rsp2w6gphjcnc7ww22qdszwovtqseqbl
==> Installing ninja-1.12.1-ywdyuqdo4mziwliedbd7vvpdh23utaek [63/96]
==> No binary for ninja-1.12.1-ywdyuqdo4mziwliedbd7vvpdh23utaek found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/82/821bdff48a3f683bc4bb3b6f0b5fe7b2d647cf65d52aeb63328c91a6c6df285a.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/93/93f4bb3234c3af04e2454c6f0ef2eca3107edd4537a70151ea66f1a1d4c22dad
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-googletest-ywdyuqdo4mziwliedbd7vvpdh23utaek/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-ninja-1.12.1-ywdyuqdo4mziwliedbd7vvpdh23utaek/spack-src/gtest
==> Applied patch https://github.com/ninja-build/ninja/commit/f14a949534d673f847c407644441c8f37e130ce9.patch?full_index=1
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.1-ywdyuqdo4mziwliedbd7vvpdh23utaek
  Stage: 0.04s.  Configure: 16.32s.  Install: 0.01s.  Post-install: 0.04s.  Total: 16.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/ninja-1.12.1-ywdyuqdo4mziwliedbd7vvpdh23utaek
==> Installing py-pip-24.3.1-l56yz5eljkqxdzqlredjvgaicdlqypia [64/96]
==> No binary for py-pip-24.3.1-l56yz5eljkqxdzqlredjvgaicdlqypia found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/37/3790624780082365f47549d032f3770eeb2b1e8bd1f7b2e02dace1afa361b4ed.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-24.3.1-l56yz5eljkqxdzqlredjvgaicdlqypia
  Stage: 0.01s.  Install: 1.84s.  Post-install: 0.14s.  Total: 2.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/py-pip-24.3.1-l56yz5eljkqxdzqlredjvgaicdlqypia
==> Installing openmpi-5.0.6-i6idj5fumb2loe3yge6cfs7mlgb7jql5 [65/96]
==> No binary for openmpi-5.0.6-i6idj5fumb2loe3yge6cfs7mlgb7jql5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bd/bd4183fcbc43477c254799b429df1a6e576c042e74a2d2f8b37d537b2ff98157.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.6-i6idj5fumb2loe3yge6cfs7mlgb7jql5
  Stage: 3.95s.  Autoreconf: 0.00s.  Configure: 51.78s.  Build: 1m 33.43s.  Install: 9.65s.  Post-install: 0.42s.  Total: 2m 39.37s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/openmpi-5.0.6-i6idj5fumb2loe3yge6cfs7mlgb7jql5
==> Installing netlib-lapack-3.12.1-q5hfg3plk4wmhokom3l23zri37qch7b2 [66/96]
==> No binary for netlib-lapack-3.12.1-q5hfg3plk4wmhokom3l23zri37qch7b2 found: installing from source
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
==> netlib-lapack: Successfully installed netlib-lapack-3.12.1-q5hfg3plk4wmhokom3l23zri37qch7b2
  Stage: 0.26s.  Cmake: 3.49s.  Build: 1m 8.28s.  Install: 0.78s.  Post-install: 0.09s.  Total: 1m 13.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/netlib-lapack-3.12.1-q5hfg3plk4wmhokom3l23zri37qch7b2
==> Installing googletest-1.15.2-qauiayfqwr3sfe2sfldqpkvwa6wk7sbd [67/96]
==> No binary for googletest-1.15.2-qauiayfqwr3sfe2sfldqpkvwa6wk7sbd found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/7b/7b42b4d6ed48810c5362c265a17faebe90dc2373c885e5216439d37927f02926.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.15.2-qauiayfqwr3sfe2sfldqpkvwa6wk7sbd
  Stage: 0.02s.  Cmake: 0.27s.  Build: 11.47s.  Install: 0.05s.  Post-install: 0.04s.  Total: 11.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/googletest-1.15.2-qauiayfqwr3sfe2sfldqpkvwa6wk7sbd
==> Installing arborx-v1.1-qqr2l5edpbb2iutndgqfndb2ylurelwq [68/96]
==> No binary for arborx-v1.1-qqr2l5edpbb2iutndgqfndb2ylurelwq found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-qqr2l5edpbb2iutndgqfndb2ylurelwq
  Stage: 0.01s.  Cmake: 0.12s.  Build: 0.02s.  Install: 0.02s.  Post-install: 0.03s.  Total: 0.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/arborx-v1.1-qqr2l5edpbb2iutndgqfndb2ylurelwq
==> Installing metis-5.1.0-lr6x2dirqccw4ztl7lfqznz2x2kgdg3p [69/96]
==> No binary for metis-5.1.0-lr6x2dirqccw4ztl7lfqznz2x2kgdg3p found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-lr6x2dirqccw4ztl7lfqznz2x2kgdg3p
  Stage: 0.10s.  Cmake: 0.37s.  Build: 1.44s.  Install: 0.07s.  Post-install: 0.03s.  Total: 2.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/metis-5.1.0-lr6x2dirqccw4ztl7lfqznz2x2kgdg3p
==> Installing jsoncpp-1.9.6-7g2ektaxcib63xtjztagobswqqduomjp [70/96]
==> No binary for jsoncpp-1.9.6-7g2ektaxcib63xtjztagobswqqduomjp found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f9/f93b6dd7ce796b13d02c108bc9f79812245a82e577581c4c9aabe57075c90ea2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.6-7g2ektaxcib63xtjztagobswqqduomjp
  Stage: 0.01s.  Cmake: 0.50s.  Build: 2.37s.  Install: 0.04s.  Post-install: 0.04s.  Total: 3.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/jsoncpp-1.9.6-7g2ektaxcib63xtjztagobswqqduomjp
==> Installing snappy-1.2.1-csgtkdbbxsxufeoo3wplc2e45m47k3sj [71/96]
==> No binary for snappy-1.2.1-csgtkdbbxsxufeoo3wplc2e45m47k3sj found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/73/736aeb64d86566d2236ddffa2865ee5d7a82d26c9016b36218fcc27ea4f09f86.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.2.1-csgtkdbbxsxufeoo3wplc2e45m47k3sj
  Stage: 0.02s.  Cmake: 1.65s.  Build: 1.18s.  Install: 0.03s.  Post-install: 0.02s.  Total: 2.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/snappy-1.2.1-csgtkdbbxsxufeoo3wplc2e45m47k3sj
==> Installing libaec-1.0.6-iniixk2deslisce3x4o6ay7j4prhzgv4 [72/96]
==> No binary for libaec-1.0.6-iniixk2deslisce3x4o6ay7j4prhzgv4 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-iniixk2deslisce3x4o6ay7j4prhzgv4
  Stage: 0.04s.  Cmake: 0.27s.  Build: 0.56s.  Install: 0.05s.  Post-install: 0.02s.  Total: 0.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/libaec-1.0.6-iniixk2deslisce3x4o6ay7j4prhzgv4
==> Installing py-wheel-0.45.1-ozuqch5ligx43pui4r5ven3y3hfqrg3a [73/96]
==> No binary for py-wheel-0.45.1-ozuqch5ligx43pui4r5ven3y3hfqrg3a found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/70/708e7481cc80179af0e556bbf0cc00b8444c7321e2700b8d8580231d13017248.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.45.1-ozuqch5ligx43pui4r5ven3y3hfqrg3a
  Stage: 0.00s.  Install: 0.33s.  Post-install: 0.03s.  Total: 0.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/py-wheel-0.45.1-ozuqch5ligx43pui4r5ven3y3hfqrg3a
==> Installing py-setuptools-76.0.0-p4i535z6hwfotmtf7redfwnud2ds2qee [74/96]
==> No binary for py-setuptools-76.0.0-p4i535z6hwfotmtf7redfwnud2ds2qee found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/19/199466a166ff664970d0ee145839f5582cb9bca7a0a3a2e795b6a9cb2308e9c6.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-76.0.0-p4i535z6hwfotmtf7redfwnud2ds2qee
  Stage: 0.01s.  Install: 0.93s.  Post-install: 0.15s.  Total: 1.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/py-setuptools-76.0.0-p4i535z6hwfotmtf7redfwnud2ds2qee
==> Installing parallel-netcdf-1.14.0-x3vrv7gapl64gtlb7gz2wqo5ou7anwpv [75/96]
==> No binary for parallel-netcdf-1.14.0-x3vrv7gapl64gtlb7gz2wqo5ou7anwpv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/57/575f189fb01c53f93b3d6ae0e506f46e19694807c81af0b9548e947995acf704.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.14.0-x3vrv7gapl64gtlb7gz2wqo5ou7anwpv
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 10.48s.  Build: 31.27s.  Install: 0.51s.  Post-install: 0.06s.  Total: 42.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/parallel-netcdf-1.14.0-x3vrv7gapl64gtlb7gz2wqo5ou7anwpv
==> Installing amgx-2.3.0-qalco6rmpofgtb4zgr462wnvx5b5xe2n [76/96]
==> No binary for amgx-2.3.0-qalco6rmpofgtb4zgr462wnvx5b5xe2n found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-qalco6rmpofgtb4zgr462wnvx5b5xe2n
  Stage: 1.09s.  Cmake: 3.96s.  Build: 5m 26.10s.  Install: 2.79s.  Post-install: 4.46s.  Total: 5m 38.50s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/amgx-2.3.0-qalco6rmpofgtb4zgr462wnvx5b5xe2n
==> Installing hdf5-1.12.2-6rxjsucsq3i3qymtlucng3hqregkskjp [77/96]
==> No binary for hdf5-1.12.2-6rxjsucsq3i3qymtlucng3hqregkskjp found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/hdf5/find_package_zlib.patch
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-6rxjsucsq3i3qymtlucng3hqregkskjp
  Stage: 0.20s.  Cmake: 9.43s.  Build: 30.53s.  Install: 7.46s.  Post-install: 0.38s.  Total: 48.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/hdf5-1.12.2-6rxjsucsq3i3qymtlucng3hqregkskjp
==> Installing parmetis-4.0.3-yvwyjwkdtr4f5n7ipjs4qlmcz3jknknl [78/96]
==> No binary for parmetis-4.0.3-yvwyjwkdtr4f5n7ipjs4qlmcz3jknknl found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-yvwyjwkdtr4f5n7ipjs4qlmcz3jknknl
  Stage: 2.34s.  Cmake: 11.64s.  Build: 6.95s.  Install: 0.54s.  Post-install: 0.04s.  Total: 21.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/parmetis-4.0.3-yvwyjwkdtr4f5n7ipjs4qlmcz3jknknl
==> Installing Tpmumps-3.0.4-2neesjplthba5ezxc5azkhsarkwizjss [79/96]
==> No binary for Tpmumps-3.0.4-2neesjplthba5ezxc5azkhsarkwizjss found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-2neesjplthba5ezxc5azkhsarkwizjss
  Stage: 3.69s.  Autoreconf: 1.08s.  Configure: 5.48s.  Build: 12.51s.  Install: 0.07s.  Post-install: 0.03s.  Total: 22.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/Tpmumps-3.0.4-2neesjplthba5ezxc5azkhsarkwizjss
==> Installing c-blosc-1.21.5-dgrioqtjlbzt3kkwrt5tq2ik5ui5oq7k [80/96]
==> No binary for c-blosc-1.21.5-dgrioqtjlbzt3kkwrt5tq2ik5ui5oq7k found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-dgrioqtjlbzt3kkwrt5tq2ik5ui5oq7k
  Stage: 0.05s.  Cmake: 0.20s.  Build: 0.69s.  Install: 0.03s.  Post-install: 0.02s.  Total: 1.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/c-blosc-1.21.5-dgrioqtjlbzt3kkwrt5tq2ik5ui5oq7k
==> Installing py-flit-core-3.10.1-nrysfnvxdqcyypuvg2uanhm7ho5zzlqz [81/96]
==> No binary for py-flit-core-3.10.1-nrysfnvxdqcyypuvg2uanhm7ho5zzlqz found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/66/66e5b87874a0d6e39691f0e22f09306736b633548670ad3c09ec9db03c5662f7.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.10.1-nrysfnvxdqcyypuvg2uanhm7ho5zzlqz
  Stage: 0.01s.  Install: 0.49s.  Post-install: 0.03s.  Total: 0.59s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/py-flit-core-3.10.1-nrysfnvxdqcyypuvg2uanhm7ho5zzlqz
==> Installing py-cython-3.0.11-ofb26bxpgplaz3vs52zjajrehzs7x737 [82/96]
==> No binary for py-cython-3.0.11-ofb26bxpgplaz3vs52zjajrehzs7x737 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/71/7146dd2af8682b4ca61331851e6aebce9fe5158e75300343f80c07ca80b1faff.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.11-ofb26bxpgplaz3vs52zjajrehzs7x737
  Stage: 0.05s.  Install: 2m 36.48s.  Post-install: 0.13s.  Total: 2m 36.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/py-cython-3.0.11-ofb26bxpgplaz3vs52zjajrehzs7x737
==> Installing meson-1.7.0-6bmhqj2egzgi4sghtf5wdgbpy2e7sec4 [83/96]
==> No binary for meson-1.7.0-6bmhqj2egzgi4sghtf5wdgbpy2e7sec4 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a6/a6ca46e2a11a0278bb6492ecd4e0520ff441b164ebfdef1e012b11beb848d26e.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.7.0-6bmhqj2egzgi4sghtf5wdgbpy2e7sec4
  Stage: 0.10s.  Install: 1.62s.  Post-install: 0.09s.  Total: 1.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/meson-1.7.0-6bmhqj2egzgi4sghtf5wdgbpy2e7sec4
==> Installing matio-1.5.26-epm6upuvmbwvteibezo4repgdpxcgx6s [84/96]
==> No binary for matio-1.5.26-epm6upuvmbwvteibezo4repgdpxcgx6s found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-epm6upuvmbwvteibezo4repgdpxcgx6s
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 3.68s.  Build: 14.41s.  Install: 0.12s.  Post-install: 0.04s.  Total: 18.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/matio-1.5.26-epm6upuvmbwvteibezo4repgdpxcgx6s
==> Installing cgns-4.5.0-xi4gydfjp7hvlf2bg3hzvt5d45yjxmp4 [85/96]
==> No binary for cgns-4.5.0-xi4gydfjp7hvlf2bg3hzvt5d45yjxmp4 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c7/c72355219318755ba0a8646a8e56ee1c138cf909c1d738d258d2774fa4b529e9.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/cgns/cgns-4.5-tk-private.patch
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.5.0-xi4gydfjp7hvlf2bg3hzvt5d45yjxmp4
  Stage: 0.03s.  Cmake: 1.05s.  Build: 26.73s.  Install: 0.08s.  Post-install: 0.05s.  Total: 28.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/cgns-4.5.0-xi4gydfjp7hvlf2bg3hzvt5d45yjxmp4
==> Installing ipopt-3.14.5-t676d6upx2jvjiftqkpob33j6av4jx5m [86/96]
==> No binary for ipopt-3.14.5-t676d6upx2jvjiftqkpob33j6av4jx5m found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-t676d6upx2jvjiftqkpob33j6av4jx5m
  Stage: 0.04s.  Autoreconf: 0.00s.  Configure: 4.02s.  Build: 1m 32.42s.  Install: 0.46s.  Post-install: 0.04s.  Total: 1m 37.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/ipopt-3.14.5-t676d6upx2jvjiftqkpob33j6av4jx5m
==> Installing netcdf-c-4.9.2-gyq2rn4hykfakiwjb4ujk3wnrjcnnncy [87/96]
==> No binary for netcdf-c-4.9.2-gyq2rn4hykfakiwjb4ujk3wnrjcnnncy found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-gyq2rn4hykfakiwjb4ujk3wnrjcnnncy
  Stage: 0.22s.  Autoreconf: 0.00s.  Configure: 9.23s.  Build: 11.01s.  Install: 0.61s.  Post-install: 0.05s.  Total: 21.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/netcdf-c-4.9.2-gyq2rn4hykfakiwjb4ujk3wnrjcnnncy
==> Installing py-packaging-24.2-hg2xkbyxb3a2jxkau73lcwfmavopwqn3 [88/96]
==> No binary for py-packaging-24.2-hg2xkbyxb3a2jxkau73lcwfmavopwqn3 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c2/c228a6dc5e932d346bc5739379109d49e8853dd8223571c7c5b55260edc0b97f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-24.2-hg2xkbyxb3a2jxkau73lcwfmavopwqn3
  Stage: 0.01s.  Install: 0.50s.  Post-install: 0.03s.  Total: 0.60s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/py-packaging-24.2-hg2xkbyxb3a2jxkau73lcwfmavopwqn3
==> Installing trilinos-15.0.0-ek4527fg7mbzsgobty5yvuc3qludru4r [89/96]
==> No binary for trilinos-15.0.0-ek4527fg7mbzsgobty5yvuc3qludru4r found: installing from source
==> Error: AttributeError: trilinos@15.0.0/ek4527fg7mbzsgobty5yvuc3qludru4r has no C, C++, or Fortran compiler

The 'trilinos' package cannot find an attribute while trying to build from sources. This might be due to a change in Spack's package format to support multiple build-systems for a single package. You can fix this by updating the build recipe, and you can also report the issue as a bug. More information at https://spack.readthedocs.io/en/latest/packaging_guide.html#installation-procedure

/projects/NT_Morph/spack/var/spack/repos/plato/packages/trilinos/package.py:486, in flag_handler:
        483                flags.append("-Wl,-undefined,dynamic_lookup")
        484
        485            # Fortran lib (assumes clang is built with gfortran!)
  >>    486            if "+fortran" in spec and spec.compiler.name in ["gcc", "clang", "apple-clang"]:
        487                fc = Executable(self.compiler.fc)
        488                libgfortran = fc(
        489                    "--print-file-name", "libgfortran." + dso_suffix, output=str


==> Warning: Skipping build of platoanalyze-develop-hlkfbncq52frzwtt4kxv6qx25n7bk5u5 since trilinos-15.0.0-ek4527fg7mbzsgobty5yvuc3qludru4r failed
==> Warning: Skipping build of morphormtests-main-z4pqn4ebbrlrcl4yehshgnpumj7dqxmg since platoanalyze-develop-hlkfbncq52frzwtt4kxv6qx25n7bk5u5 failed
==> Warning: Skipping build of platoengine-develop-pjcjo556w2vacgt7q6l5istewagj6dx2 since trilinos-15.0.0-ek4527fg7mbzsgobty5yvuc3qludru4r failed
==> Installing py-pyproject-metadata-0.7.1-rdj7hqaqkgeannvlttduz42kkgrjcwqi [90/96]
==> No binary for py-pyproject-metadata-0.7.1-rdj7hqaqkgeannvlttduz42kkgrjcwqi found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-rdj7hqaqkgeannvlttduz42kkgrjcwqi
  Stage: 0.01s.  Install: 0.64s.  Post-install: 0.03s.  Total: 0.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/py-pyproject-metadata-0.7.1-rdj7hqaqkgeannvlttduz42kkgrjcwqi
==> Installing py-meson-python-0.16.0-y5e5f5ucazmvoj72ssf56ng5ea3eih2x [91/96]
==> No binary for py-meson-python-0.16.0-y5e5f5ucazmvoj72ssf56ng5ea3eih2x found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/90/9068c17e36c89d6c7ff709fffb2a8a9925e8cd0b02629728e5ceaf2ec505cb5f.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.16.0-y5e5f5ucazmvoj72ssf56ng5ea3eih2x
  Stage: 0.01s.  Install: 0.98s.  Post-install: 0.03s.  Total: 1.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/py-meson-python-0.16.0-y5e5f5ucazmvoj72ssf56ng5ea3eih2x
==> Installing py-numpy-2.2.4-ammsw766kw3kxn4452s3op5hd65urorv [92/96]
==> No binary for py-numpy-2.2.4-ammsw766kw3kxn4452s3op5hd65urorv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9b/9ba03692a45d3eef66559efe1d1096c4b9b75c0986b5dff5530c378fb8331d4f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-2.2.4-ammsw766kw3kxn4452s3op5hd65urorv
  Stage: 0.25s.  Install: 44.16s.  Post-install: 0.24s.  Total: 44.73s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/py-numpy-2.2.4-ammsw766kw3kxn4452s3op5hd65urorv
==> Installing nlopt-2.9.1-crqnv5jhacvas7aynxleaegwkzptmutz [93/96]
==> No binary for nlopt-2.9.1-crqnv5jhacvas7aynxleaegwkzptmutz found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/1e/1e6c33f8cbdc4138d525f3326c231f14ed50d99345561e85285638c49b64ee93.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.9.1-crqnv5jhacvas7aynxleaegwkzptmutz
  Stage: 0.03s.  Cmake: 1.61s.  Build: 5.40s.  Install: 0.05s.  Post-install: 0.09s.  Total: 7.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-cascadelake/nlopt-2.9.1-crqnv5jhacvas7aynxleaegwkzptmutz
==> Error: morphormtests-main-z4pqn4ebbrlrcl4yehshgnpumj7dqxmg: Package was not installed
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
