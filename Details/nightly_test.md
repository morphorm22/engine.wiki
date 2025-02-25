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
+++ '[' -f /proc/682847/exe ']'
++++ readlink /proc/682847/exe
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
+ echo '{"schemaVersion":1,"label":"Today is","message":"Tue Feb 25 01:06:51 AM MST 2025","color":"blue"}'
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
==> Error: failed to concretize `morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk` for the following reasons:
     1. Cannot satisfy 'python@3.11.7'
     2. Cannot satisfy 'python@3.11.7'
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
     3. Cannot satisfy 'python@:3.13' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
        required because py-cython depends on python@:3.13 
          required because py-numpy depends on py-cython@0.29.34: when @1.26: 
          required because py-numpy depends on py-cython@3.0.6: when @2: 
     4. Cannot satisfy 'python@3.9:' and 'python@3.11.7
        required because py-setuptools depends on python@3.9: when @75.4: 
          required because py-pyproject-metadata depends on py-setuptools@42: 
            required because py-meson-python depends on py-pyproject-metadata@0.5: 
              required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
            required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
            required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
          required because meson depends on py-setuptools@42: when @0.62.0: 
            required because py-meson-python depends on meson@0.62: 
            required because py-meson-python depends on meson@0.63.3: when @0.11: 
          required because py-cython depends on py-setuptools@66: when ^python@3.12: 
            required because esp depends on python@3.8: when @121Lin 
            required because platoanalyze depends on python@3.11.7 when +python 
              required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
            required because platoengine depends on python@3.8: when +expy 
              required because platoanalyze depends on platoengine+esp when +esp 
              required because platoanalyze depends on platoengine+geometry when +geometry 
              required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
              required because platoanalyze depends on platoengine+expy when +python 
              required because platoanalyze depends on platoengine+expy when +verificationtests 
            required because py-numpy depends on python@3.10:3.13 when @2.1: 
            required because py-packaging depends on python@3.7: when @22: 
              required because py-pyproject-metadata depends on py-packaging@19: 
              required because py-meson-python depends on py-packaging@19: when @0.16: 
            required because py-wheel depends on python+ctypes 
            required because py-wheel depends on python@3.7: when @0.38: 
            required because re2c depends on python@3.7: when @3.1 
              required because ninja depends on re2c@0.11.3: when +re2c 
                required because meson depends on ninja@1.8.2: when @0.62.0: 
            required because meson depends on python@3.5: 
            required because meson depends on python@3.6: when @0.57.0: 
            required because meson depends on python@3.7: when @0.62.0: 
            required because py-cython depends on python@:3.13 
              required because py-numpy depends on py-cython@0.29.34: when @1.26: 
              required because py-numpy depends on py-cython@3.0.6: when @2: 
            required because py-flit-core depends on python@2.7,3.4: 
              required because py-packaging depends on py-flit-core@3.3: when @22: 
            required because py-flit-core depends on python@3.4: when @3: 
            required because py-flit-core depends on python@3.6: when @3.4: 
            required because py-pip depends on python@3.7: when @22: 
              required because py-numpy depends on py-pip@23.1: when @1.26: 
            required because py-pip depends on python@3.8: when @24.1: 
            required because py-setuptools depends on python@3.6: when @51: 
            required because py-setuptools depends on python@3.7: when @59.7: 
            required because py-setuptools depends on python@3.8: when @68.1: 
            required because py-numpy depends on py-cython@0.29.34: when @1.26: 
            required because py-numpy depends on py-cython@3.0.6: when @2: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
     5. Cannot satisfy 'python@3.8:' and 'python@3.11.7
        required because esp depends on python@3.8: when @121Lin 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
     6. Cannot satisfy 'python@3.8:' and 'python@3.11.7
        required because py-setuptools depends on python@3.8: when @68.1: 
          required because py-pyproject-metadata depends on py-setuptools@42: 
            required because py-meson-python depends on py-pyproject-metadata@0.5: 
              required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
            required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
            required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
          required because meson depends on py-setuptools@42: when @0.62.0: 
            required because py-meson-python depends on meson@0.62: 
            required because py-meson-python depends on meson@0.63.3: when @0.11: 
          required because py-cython depends on py-setuptools@66: when ^python@3.12: 
            required because esp depends on python@3.8: when @121Lin 
            required because platoanalyze depends on python@3.11.7 when +python 
              required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
            required because platoengine depends on python@3.8: when +expy 
              required because platoanalyze depends on platoengine+esp when +esp 
              required because platoanalyze depends on platoengine+geometry when +geometry 
              required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
              required because platoanalyze depends on platoengine+expy when +python 
              required because platoanalyze depends on platoengine+expy when +verificationtests 
            required because py-numpy depends on python@3.10:3.13 when @2.1: 
            required because py-packaging depends on python@3.7: when @22: 
              required because py-pyproject-metadata depends on py-packaging@19: 
              required because py-meson-python depends on py-packaging@19: when @0.16: 
            required because py-wheel depends on python+ctypes 
            required because py-wheel depends on python@3.7: when @0.38: 
            required because re2c depends on python@3.7: when @3.1 
              required because ninja depends on re2c@0.11.3: when +re2c 
                required because meson depends on ninja@1.8.2: when @0.62.0: 
            required because meson depends on python@3.5: 
            required because meson depends on python@3.6: when @0.57.0: 
            required because meson depends on python@3.7: when @0.62.0: 
            required because py-cython depends on python@:3.13 
              required because py-numpy depends on py-cython@0.29.34: when @1.26: 
              required because py-numpy depends on py-cython@3.0.6: when @2: 
            required because py-flit-core depends on python@2.7,3.4: 
              required because py-packaging depends on py-flit-core@3.3: when @22: 
            required because py-flit-core depends on python@3.4: when @3: 
            required because py-flit-core depends on python@3.6: when @3.4: 
            required because py-pip depends on python@3.7: when @22: 
              required because py-numpy depends on py-pip@23.1: when @1.26: 
            required because py-pip depends on python@3.8: when @24.1: 
            required because py-setuptools depends on python@3.6: when @51: 
            required because py-setuptools depends on python@3.7: when @59.7: 
            required because py-setuptools depends on python@3.9: when @75.4: 
            required because py-numpy depends on py-cython@0.29.34: when @1.26: 
            required because py-numpy depends on py-cython@3.0.6: when @2: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
     7. Cannot satisfy 'python@3.8:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
        required because py-pip depends on python@3.8: when @24.1: 
          required because py-numpy depends on py-pip@23.1: when @1.26: 
     8. Cannot satisfy 'python@3.8:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
        required because platoengine depends on python@3.8: when +expy 
          required because platoanalyze depends on platoengine+esp when +esp 
            required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
          required because platoanalyze depends on platoengine+geometry when +geometry 
          required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
          required because platoanalyze depends on platoengine+expy when +python 
          required because platoanalyze depends on platoengine+expy when +verificationtests 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
     9. Cannot satisfy 'python@3.7:' and 'python@3.11.7
        required because re2c depends on python@3.7: when @3.1 
          required because ninja depends on re2c@0.11.3: when +re2c 
            required because meson depends on ninja@1.8.2: when @0.62.0: 
              required because py-meson-python depends on meson@0.62: 
                required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
              required because py-meson-python depends on meson@0.63.3: when @0.11: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
    10. Cannot satisfy 'python@3.7:' and 'python@3.11.7
        required because py-wheel depends on python@3.7: when @0.38: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
    11. Cannot satisfy 'python@3.7:' and 'python@3.11.7
        required because py-setuptools depends on python@3.7: when @59.7: 
          required because py-pyproject-metadata depends on py-setuptools@42: 
            required because py-meson-python depends on py-pyproject-metadata@0.5: 
              required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
            required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
            required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
          required because meson depends on py-setuptools@42: when @0.62.0: 
            required because py-meson-python depends on meson@0.62: 
            required because py-meson-python depends on meson@0.63.3: when @0.11: 
          required because py-cython depends on py-setuptools@66: when ^python@3.12: 
            required because esp depends on python@3.8: when @121Lin 
            required because platoanalyze depends on python@3.11.7 when +python 
              required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
            required because platoengine depends on python@3.8: when +expy 
              required because platoanalyze depends on platoengine+esp when +esp 
              required because platoanalyze depends on platoengine+geometry when +geometry 
              required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
              required because platoanalyze depends on platoengine+expy when +python 
              required because platoanalyze depends on platoengine+expy when +verificationtests 
            required because py-numpy depends on python@3.10:3.13 when @2.1: 
            required because py-packaging depends on python@3.7: when @22: 
              required because py-pyproject-metadata depends on py-packaging@19: 
              required because py-meson-python depends on py-packaging@19: when @0.16: 
            required because py-wheel depends on python+ctypes 
            required because py-wheel depends on python@3.7: when @0.38: 
            required because re2c depends on python@3.7: when @3.1 
              required because ninja depends on re2c@0.11.3: when +re2c 
                required because meson depends on ninja@1.8.2: when @0.62.0: 
            required because meson depends on python@3.5: 
            required because meson depends on python@3.6: when @0.57.0: 
            required because meson depends on python@3.7: when @0.62.0: 
            required because py-cython depends on python@:3.13 
              required because py-numpy depends on py-cython@0.29.34: when @1.26: 
              required because py-numpy depends on py-cython@3.0.6: when @2: 
            required because py-flit-core depends on python@2.7,3.4: 
              required because py-packaging depends on py-flit-core@3.3: when @22: 
            required because py-flit-core depends on python@3.4: when @3: 
            required because py-flit-core depends on python@3.6: when @3.4: 
            required because py-pip depends on python@3.7: when @22: 
              required because py-numpy depends on py-pip@23.1: when @1.26: 
            required because py-pip depends on python@3.8: when @24.1: 
            required because py-setuptools depends on python@3.6: when @51: 
            required because py-setuptools depends on python@3.8: when @68.1: 
            required because py-setuptools depends on python@3.9: when @75.4: 
            required because py-numpy depends on py-cython@0.29.34: when @1.26: 
            required because py-numpy depends on py-cython@3.0.6: when @2: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
    12. Cannot satisfy 'python@3.7:' and 'python@3.11.7
        required because py-pip depends on python@3.7: when @22: 
          required because py-numpy depends on py-pip@23.1: when @1.26: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
    13. Cannot satisfy 'python@3.7:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
        required because py-packaging depends on python@3.7: when @22: 
          required because py-pyproject-metadata depends on py-packaging@19: 
            required because py-meson-python depends on py-pyproject-metadata@0.5: 
              required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
            required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
            required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
          required because py-meson-python depends on py-packaging@19: when @0.16: 
    14. Cannot satisfy 'python@3.7:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
        required because meson depends on python@3.7: when @0.62.0: 
          required because py-meson-python depends on meson@0.62: 
            required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
          required because py-meson-python depends on meson@0.63.3: when @0.11: 
    15. Cannot satisfy 'python@3.6:' and 'python@3.11.7
        required because py-setuptools depends on python@3.6: when @51: 
          required because py-pyproject-metadata depends on py-setuptools@42: 
            required because py-meson-python depends on py-pyproject-metadata@0.5: 
              required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
            required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
            required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
          required because meson depends on py-setuptools@42: when @0.62.0: 
            required because py-meson-python depends on meson@0.62: 
            required because py-meson-python depends on meson@0.63.3: when @0.11: 
          required because py-cython depends on py-setuptools@66: when ^python@3.12: 
            required because esp depends on python@3.8: when @121Lin 
            required because platoanalyze depends on python@3.11.7 when +python 
              required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
            required because platoengine depends on python@3.8: when +expy 
              required because platoanalyze depends on platoengine+esp when +esp 
              required because platoanalyze depends on platoengine+geometry when +geometry 
              required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
              required because platoanalyze depends on platoengine+expy when +python 
              required because platoanalyze depends on platoengine+expy when +verificationtests 
            required because py-numpy depends on python@3.10:3.13 when @2.1: 
            required because py-packaging depends on python@3.7: when @22: 
              required because py-pyproject-metadata depends on py-packaging@19: 
              required because py-meson-python depends on py-packaging@19: when @0.16: 
            required because py-wheel depends on python+ctypes 
            required because py-wheel depends on python@3.7: when @0.38: 
            required because re2c depends on python@3.7: when @3.1 
              required because ninja depends on re2c@0.11.3: when +re2c 
                required because meson depends on ninja@1.8.2: when @0.62.0: 
            required because meson depends on python@3.5: 
            required because meson depends on python@3.6: when @0.57.0: 
            required because meson depends on python@3.7: when @0.62.0: 
            required because py-cython depends on python@:3.13 
              required because py-numpy depends on py-cython@0.29.34: when @1.26: 
              required because py-numpy depends on py-cython@3.0.6: when @2: 
            required because py-flit-core depends on python@2.7,3.4: 
              required because py-packaging depends on py-flit-core@3.3: when @22: 
            required because py-flit-core depends on python@3.4: when @3: 
            required because py-flit-core depends on python@3.6: when @3.4: 
            required because py-pip depends on python@3.7: when @22: 
              required because py-numpy depends on py-pip@23.1: when @1.26: 
            required because py-pip depends on python@3.8: when @24.1: 
            required because py-setuptools depends on python@3.7: when @59.7: 
            required because py-setuptools depends on python@3.8: when @68.1: 
            required because py-setuptools depends on python@3.9: when @75.4: 
            required because py-numpy depends on py-cython@0.29.34: when @1.26: 
            required because py-numpy depends on py-cython@3.0.6: when @2: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
    16. Cannot satisfy 'python@3.6:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
        required because py-flit-core depends on python@3.6: when @3.4: 
          required because py-packaging depends on py-flit-core@3.3: when @22: 
            required because py-pyproject-metadata depends on py-packaging@19: 
              required because py-meson-python depends on py-pyproject-metadata@0.5: 
                required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
              required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
              required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
            required because py-meson-python depends on py-packaging@19: when @0.16: 
    17. Cannot satisfy 'python@3.6:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
        required because meson depends on python@3.6: when @0.57.0: 
          required because py-meson-python depends on meson@0.62: 
            required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
          required because py-meson-python depends on meson@0.63.3: when @0.11: 
    18. Cannot satisfy 'python@3.5:' and 'python@3.11.7
        required because meson depends on python@3.5: 
          required because py-meson-python depends on meson@0.62: 
            required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
          required because py-meson-python depends on meson@0.63.3: when @0.11: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
    19. Cannot satisfy 'python@3.4:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
        required because py-flit-core depends on python@3.4: when @3: 
          required because py-packaging depends on py-flit-core@3.3: when @22: 
            required because py-pyproject-metadata depends on py-packaging@19: 
              required because py-meson-python depends on py-pyproject-metadata@0.5: 
                required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
              required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
              required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
            required because py-meson-python depends on py-packaging@19: when @0.16: 
    20. Cannot satisfy 'python@3.10:3.13' and 'python@3.11.7
        required because py-numpy depends on python@3.10:3.13 when @2.1: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
    21. Cannot satisfy 'python@2.7,3.4:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
        required because py-flit-core depends on python@2.7,3.4: 
          required because py-packaging depends on py-flit-core@3.3: when @22: 
            required because py-pyproject-metadata depends on py-packaging@19: 
              required because py-meson-python depends on py-pyproject-metadata@0.5: 
                required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
              required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
              required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
            required because py-meson-python depends on py-packaging@19: when @0.16: 
+ return 1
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
==> Error: failed to concretize `morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk` for the following reasons:
     1. Cannot satisfy 'python@3.11.7'
     2. Cannot satisfy 'python@3.11.7'
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
     3. Cannot satisfy 'python@:3.13' and 'python@3.11.7
        required because py-cython depends on python@:3.13 
          required because py-numpy depends on py-cython@0.29.34: when @1.26: 
          required because py-numpy depends on py-cython@3.0.6: when @2: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
     4. Cannot satisfy 'python@3.9:' and 'python@3.11.7
        required because py-setuptools depends on python@3.9: when @75.4: 
          required because py-pyproject-metadata depends on py-setuptools@42: 
            required because py-meson-python depends on py-pyproject-metadata@0.5: 
              required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
            required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
            required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
          required because meson depends on py-setuptools@42: when @0.62.0: 
            required because py-meson-python depends on meson@0.62: 
            required because py-meson-python depends on meson@0.63.3: when @0.11: 
          required because py-cython depends on py-setuptools@66: when ^python@3.12: 
            required because esp depends on python@3.8: when @121Lin 
            required because platoanalyze depends on python@3.11.7 when +python 
              required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
            required because platoengine depends on python@3.8: when +expy 
              required because platoanalyze depends on platoengine+esp when +esp 
              required because platoanalyze depends on platoengine+geometry when +geometry 
              required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
              required because platoanalyze depends on platoengine+expy when +python 
              required because platoanalyze depends on platoengine+expy when +verificationtests 
            required because py-numpy depends on python@3.10:3.13 when @2.1: 
            required because py-packaging depends on python@3.7: when @22: 
              required because py-pyproject-metadata depends on py-packaging@19: 
              required because py-meson-python depends on py-packaging@19: when @0.16: 
            required because py-wheel depends on python+ctypes 
            required because py-wheel depends on python@3.7: when @0.38: 
            required because re2c depends on python@3.7: when @3.1 
              required because ninja depends on re2c@0.11.3: when +re2c 
                required because meson depends on ninja@1.8.2: when @0.62.0: 
            required because meson depends on python@3.5: 
            required because meson depends on python@3.6: when @0.57.0: 
            required because meson depends on python@3.7: when @0.62.0: 
            required because py-cython depends on python@:3.13 
              required because py-numpy depends on py-cython@0.29.34: when @1.26: 
              required because py-numpy depends on py-cython@3.0.6: when @2: 
            required because py-flit-core depends on python@2.7,3.4: 
              required because py-packaging depends on py-flit-core@3.3: when @22: 
            required because py-flit-core depends on python@3.4: when @3: 
            required because py-flit-core depends on python@3.6: when @3.4: 
            required because py-pip depends on python@3.7: when @22: 
              required because py-numpy depends on py-pip@23.1: when @1.26: 
            required because py-pip depends on python@3.8: when @24.1: 
            required because py-setuptools depends on python@3.6: when @51: 
            required because py-setuptools depends on python@3.7: when @59.7: 
            required because py-setuptools depends on python@3.8: when @68.1: 
            required because py-numpy depends on py-cython@0.29.34: when @1.26: 
            required because py-numpy depends on py-cython@3.0.6: when @2: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
     5. Cannot satisfy 'python@3.8:' and 'python@3.11.7
        required because esp depends on python@3.8: when @121Lin 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
     6. Cannot satisfy 'python@3.8:' and 'python@3.11.7
        required because py-setuptools depends on python@3.8: when @68.1: 
          required because py-pyproject-metadata depends on py-setuptools@42: 
            required because py-meson-python depends on py-pyproject-metadata@0.5: 
              required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
            required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
            required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
          required because meson depends on py-setuptools@42: when @0.62.0: 
            required because py-meson-python depends on meson@0.62: 
            required because py-meson-python depends on meson@0.63.3: when @0.11: 
          required because py-cython depends on py-setuptools@66: when ^python@3.12: 
            required because esp depends on python@3.8: when @121Lin 
            required because platoanalyze depends on python@3.11.7 when +python 
              required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
            required because platoengine depends on python@3.8: when +expy 
              required because platoanalyze depends on platoengine+esp when +esp 
              required because platoanalyze depends on platoengine+geometry when +geometry 
              required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
              required because platoanalyze depends on platoengine+expy when +python 
              required because platoanalyze depends on platoengine+expy when +verificationtests 
            required because py-numpy depends on python@3.10:3.13 when @2.1: 
            required because py-packaging depends on python@3.7: when @22: 
              required because py-pyproject-metadata depends on py-packaging@19: 
              required because py-meson-python depends on py-packaging@19: when @0.16: 
            required because py-wheel depends on python+ctypes 
            required because py-wheel depends on python@3.7: when @0.38: 
            required because re2c depends on python@3.7: when @3.1 
              required because ninja depends on re2c@0.11.3: when +re2c 
                required because meson depends on ninja@1.8.2: when @0.62.0: 
            required because meson depends on python@3.5: 
            required because meson depends on python@3.6: when @0.57.0: 
            required because meson depends on python@3.7: when @0.62.0: 
            required because py-cython depends on python@:3.13 
              required because py-numpy depends on py-cython@0.29.34: when @1.26: 
              required because py-numpy depends on py-cython@3.0.6: when @2: 
            required because py-flit-core depends on python@2.7,3.4: 
              required because py-packaging depends on py-flit-core@3.3: when @22: 
            required because py-flit-core depends on python@3.4: when @3: 
            required because py-flit-core depends on python@3.6: when @3.4: 
            required because py-pip depends on python@3.7: when @22: 
              required because py-numpy depends on py-pip@23.1: when @1.26: 
            required because py-pip depends on python@3.8: when @24.1: 
            required because py-setuptools depends on python@3.6: when @51: 
            required because py-setuptools depends on python@3.7: when @59.7: 
            required because py-setuptools depends on python@3.9: when @75.4: 
            required because py-numpy depends on py-cython@0.29.34: when @1.26: 
            required because py-numpy depends on py-cython@3.0.6: when @2: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
     7. Cannot satisfy 'python@3.8:' and 'python@3.11.7
        required because py-pip depends on python@3.8: when @24.1: 
          required because py-numpy depends on py-pip@23.1: when @1.26: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
     8. Cannot satisfy 'python@3.8:' and 'python@3.11.7
        required because platoengine depends on python@3.8: when +expy 
          required because platoanalyze depends on platoengine+esp when +esp 
            required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
          required because platoanalyze depends on platoengine+geometry when +geometry 
          required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
          required because platoanalyze depends on platoengine+expy when +python 
          required because platoanalyze depends on platoengine+expy when +verificationtests 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
     9. Cannot satisfy 'python@3.7:' and 'python@3.11.7
        required because re2c depends on python@3.7: when @3.1 
          required because ninja depends on re2c@0.11.3: when +re2c 
            required because meson depends on ninja@1.8.2: when @0.62.0: 
              required because py-meson-python depends on meson@0.62: 
                required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
              required because py-meson-python depends on meson@0.63.3: when @0.11: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
    10. Cannot satisfy 'python@3.7:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
        required because py-wheel depends on python@3.7: when @0.38: 
    11. Cannot satisfy 'python@3.7:' and 'python@3.11.7
        required because py-setuptools depends on python@3.7: when @59.7: 
          required because py-pyproject-metadata depends on py-setuptools@42: 
            required because py-meson-python depends on py-pyproject-metadata@0.5: 
              required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
            required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
            required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
          required because meson depends on py-setuptools@42: when @0.62.0: 
            required because py-meson-python depends on meson@0.62: 
            required because py-meson-python depends on meson@0.63.3: when @0.11: 
          required because py-cython depends on py-setuptools@66: when ^python@3.12: 
            required because esp depends on python@3.8: when @121Lin 
            required because platoanalyze depends on python@3.11.7 when +python 
              required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
            required because platoengine depends on python@3.8: when +expy 
              required because platoanalyze depends on platoengine+esp when +esp 
              required because platoanalyze depends on platoengine+geometry when +geometry 
              required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
              required because platoanalyze depends on platoengine+expy when +python 
              required because platoanalyze depends on platoengine+expy when +verificationtests 
            required because py-numpy depends on python@3.10:3.13 when @2.1: 
            required because py-packaging depends on python@3.7: when @22: 
              required because py-pyproject-metadata depends on py-packaging@19: 
              required because py-meson-python depends on py-packaging@19: when @0.16: 
            required because py-wheel depends on python+ctypes 
            required because py-wheel depends on python@3.7: when @0.38: 
            required because re2c depends on python@3.7: when @3.1 
              required because ninja depends on re2c@0.11.3: when +re2c 
                required because meson depends on ninja@1.8.2: when @0.62.0: 
            required because meson depends on python@3.5: 
            required because meson depends on python@3.6: when @0.57.0: 
            required because meson depends on python@3.7: when @0.62.0: 
            required because py-cython depends on python@:3.13 
              required because py-numpy depends on py-cython@0.29.34: when @1.26: 
              required because py-numpy depends on py-cython@3.0.6: when @2: 
            required because py-flit-core depends on python@2.7,3.4: 
              required because py-packaging depends on py-flit-core@3.3: when @22: 
            required because py-flit-core depends on python@3.4: when @3: 
            required because py-flit-core depends on python@3.6: when @3.4: 
            required because py-pip depends on python@3.7: when @22: 
              required because py-numpy depends on py-pip@23.1: when @1.26: 
            required because py-pip depends on python@3.8: when @24.1: 
            required because py-setuptools depends on python@3.6: when @51: 
            required because py-setuptools depends on python@3.8: when @68.1: 
            required because py-setuptools depends on python@3.9: when @75.4: 
            required because py-numpy depends on py-cython@0.29.34: when @1.26: 
            required because py-numpy depends on py-cython@3.0.6: when @2: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
    12. Cannot satisfy 'python@3.7:' and 'python@3.11.7
        required because py-pip depends on python@3.7: when @22: 
          required because py-numpy depends on py-pip@23.1: when @1.26: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
    13. Cannot satisfy 'python@3.7:' and 'python@3.11.7
        required because py-packaging depends on python@3.7: when @22: 
          required because py-pyproject-metadata depends on py-packaging@19: 
            required because py-meson-python depends on py-pyproject-metadata@0.5: 
              required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
            required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
            required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
          required because py-meson-python depends on py-packaging@19: when @0.16: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
    14. Cannot satisfy 'python@3.7:' and 'python@3.11.7
        required because meson depends on python@3.7: when @0.62.0: 
          required because py-meson-python depends on meson@0.62: 
            required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
          required because py-meson-python depends on meson@0.63.3: when @0.11: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
    15. Cannot satisfy 'python@3.6:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
        required because py-setuptools depends on python@3.6: when @51: 
          required because py-pyproject-metadata depends on py-setuptools@42: 
            required because py-meson-python depends on py-pyproject-metadata@0.5: 
              required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
            required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
            required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
          required because meson depends on py-setuptools@42: when @0.62.0: 
            required because py-meson-python depends on meson@0.62: 
            required because py-meson-python depends on meson@0.63.3: when @0.11: 
          required because py-cython depends on py-setuptools@66: when ^python@3.12: 
            required because esp depends on python@3.8: when @121Lin 
            required because platoanalyze depends on python@3.11.7 when +python 
              required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
            required because platoengine depends on python@3.8: when +expy 
              required because platoanalyze depends on platoengine+esp when +esp 
              required because platoanalyze depends on platoengine+geometry when +geometry 
              required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
              required because platoanalyze depends on platoengine+expy when +python 
              required because platoanalyze depends on platoengine+expy when +verificationtests 
            required because py-numpy depends on python@3.10:3.13 when @2.1: 
            required because py-packaging depends on python@3.7: when @22: 
              required because py-pyproject-metadata depends on py-packaging@19: 
              required because py-meson-python depends on py-packaging@19: when @0.16: 
            required because py-wheel depends on python+ctypes 
            required because py-wheel depends on python@3.7: when @0.38: 
            required because re2c depends on python@3.7: when @3.1 
              required because ninja depends on re2c@0.11.3: when +re2c 
                required because meson depends on ninja@1.8.2: when @0.62.0: 
            required because meson depends on python@3.5: 
            required because meson depends on python@3.6: when @0.57.0: 
            required because meson depends on python@3.7: when @0.62.0: 
            required because py-cython depends on python@:3.13 
              required because py-numpy depends on py-cython@0.29.34: when @1.26: 
              required because py-numpy depends on py-cython@3.0.6: when @2: 
            required because py-flit-core depends on python@2.7,3.4: 
              required because py-packaging depends on py-flit-core@3.3: when @22: 
            required because py-flit-core depends on python@3.4: when @3: 
            required because py-flit-core depends on python@3.6: when @3.4: 
            required because py-pip depends on python@3.7: when @22: 
              required because py-numpy depends on py-pip@23.1: when @1.26: 
            required because py-pip depends on python@3.8: when @24.1: 
            required because py-setuptools depends on python@3.7: when @59.7: 
            required because py-setuptools depends on python@3.8: when @68.1: 
            required because py-setuptools depends on python@3.9: when @75.4: 
            required because py-numpy depends on py-cython@0.29.34: when @1.26: 
            required because py-numpy depends on py-cython@3.0.6: when @2: 
    16. Cannot satisfy 'python@3.6:' and 'python@3.11.7
        required because py-flit-core depends on python@3.6: when @3.4: 
          required because py-packaging depends on py-flit-core@3.3: when @22: 
            required because py-pyproject-metadata depends on py-packaging@19: 
              required because py-meson-python depends on py-pyproject-metadata@0.5: 
                required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
              required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
              required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
            required because py-meson-python depends on py-packaging@19: when @0.16: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
    17. Cannot satisfy 'python@3.6:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
        required because meson depends on python@3.6: when @0.57.0: 
          required because py-meson-python depends on meson@0.62: 
            required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
          required because py-meson-python depends on meson@0.63.3: when @0.11: 
    18. Cannot satisfy 'python@3.5:' and 'python@3.11.7
        required because meson depends on python@3.5: 
          required because py-meson-python depends on meson@0.62: 
            required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
          required because py-meson-python depends on meson@0.63.3: when @0.11: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
    19. Cannot satisfy 'python@3.4:' and 'python@3.11.7
        required because py-flit-core depends on python@3.4: when @3: 
          required because py-packaging depends on py-flit-core@3.3: when @22: 
            required because py-pyproject-metadata depends on py-packaging@19: 
              required because py-meson-python depends on py-pyproject-metadata@0.5: 
                required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
              required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
              required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
            required because py-meson-python depends on py-packaging@19: when @0.16: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
    20. Cannot satisfy 'python@3.10:3.13' and 'python@3.11.7
        required because py-numpy depends on python@3.10:3.13 when @2.1: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
    21. Cannot satisfy 'python@2.7,3.4:' and 'python@3.11.7
        required because py-flit-core depends on python@2.7,3.4: 
          required because py-packaging depends on py-flit-core@3.3: when @22: 
            required because py-pyproject-metadata depends on py-packaging@19: 
              required because py-meson-python depends on py-pyproject-metadata@0.5: 
                required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
              required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
              required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
            required because py-meson-python depends on py-packaging@19: when @0.16: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+hex ^netlib-lapack ^openblas ^platoanalyze@develop~amgx~cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk requested explicitly 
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
==> Error: failed to concretize `morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int` for the following reasons:
     1. Cannot satisfy 'python@3.11.7'
     2. Cannot satisfy 'python@3.11.7'
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
     3. Cannot satisfy 'python@:3.13' and 'python@3.11.7
        required because py-cython depends on python@:3.13 
          required because py-numpy depends on py-cython@0.29.34: when @1.26: 
          required because py-numpy depends on py-cython@3.0.6: when @2: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
     4. Cannot satisfy 'python@3.9:' and 'python@3.11.7
        required because py-setuptools depends on python@3.9: when @75.4: 
          required because py-pyproject-metadata depends on py-setuptools@42: 
            required because py-meson-python depends on py-pyproject-metadata@0.5: 
              required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
            required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
            required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
          required because meson depends on py-setuptools@42: when @0.62.0: 
            required because py-meson-python depends on meson@0.62: 
            required because py-meson-python depends on meson@0.63.3: when @0.11: 
          required because py-cython depends on py-setuptools@66: when ^python@3.12: 
            required because esp depends on python@3.8: when @121Lin 
            required because platoanalyze depends on python@3.11.7 when +python 
              required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
            required because platoengine depends on python@3.8: when +expy 
              required because platoanalyze depends on platoengine+esp when +esp 
              required because platoanalyze depends on platoengine+geometry when +geometry 
              required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
              required because platoanalyze depends on platoengine+expy when +python 
              required because platoanalyze depends on platoengine+expy when +verificationtests 
            required because py-numpy depends on python@3.10:3.13 when @2.1: 
            required because py-packaging depends on python@3.7: when @22: 
              required because py-pyproject-metadata depends on py-packaging@19: 
              required because py-meson-python depends on py-packaging@19: when @0.16: 
            required because py-wheel depends on python+ctypes 
            required because py-wheel depends on python@3.7: when @0.38: 
            required because re2c depends on python@3.7: when @3.1 
              required because ninja depends on re2c@0.11.3: when +re2c 
                required because meson depends on ninja@1.8.2: when @0.62.0: 
            required because meson depends on python@3.5: 
            required because meson depends on python@3.6: when @0.57.0: 
            required because meson depends on python@3.7: when @0.62.0: 
            required because py-cython depends on python@:3.13 
              required because py-numpy depends on py-cython@0.29.34: when @1.26: 
              required because py-numpy depends on py-cython@3.0.6: when @2: 
            required because py-flit-core depends on python@2.7,3.4: 
              required because py-packaging depends on py-flit-core@3.3: when @22: 
            required because py-flit-core depends on python@3.4: when @3: 
            required because py-flit-core depends on python@3.6: when @3.4: 
            required because py-pip depends on python@3.7: when @22: 
              required because py-numpy depends on py-pip@23.1: when @1.26: 
            required because py-pip depends on python@3.8: when @24.1: 
            required because py-setuptools depends on python@3.6: when @51: 
            required because py-setuptools depends on python@3.7: when @59.7: 
            required because py-setuptools depends on python@3.8: when @68.1: 
            required because py-numpy depends on py-cython@0.29.34: when @1.26: 
            required because py-numpy depends on py-cython@3.0.6: when @2: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
     5. Cannot satisfy 'python@3.8:' and 'python@3.11.7
        required because esp depends on python@3.8: when @121Lin 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
     6. Cannot satisfy 'python@3.8:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because py-setuptools depends on python@3.8: when @68.1: 
          required because py-pyproject-metadata depends on py-setuptools@42: 
            required because py-meson-python depends on py-pyproject-metadata@0.5: 
              required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
            required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
            required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
          required because meson depends on py-setuptools@42: when @0.62.0: 
            required because py-meson-python depends on meson@0.62: 
            required because py-meson-python depends on meson@0.63.3: when @0.11: 
          required because py-cython depends on py-setuptools@66: when ^python@3.12: 
            required because esp depends on python@3.8: when @121Lin 
            required because platoanalyze depends on python@3.11.7 when +python 
              required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
            required because platoengine depends on python@3.8: when +expy 
              required because platoanalyze depends on platoengine+esp when +esp 
              required because platoanalyze depends on platoengine+geometry when +geometry 
              required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
              required because platoanalyze depends on platoengine+expy when +python 
              required because platoanalyze depends on platoengine+expy when +verificationtests 
            required because py-numpy depends on python@3.10:3.13 when @2.1: 
            required because py-packaging depends on python@3.7: when @22: 
              required because py-pyproject-metadata depends on py-packaging@19: 
              required because py-meson-python depends on py-packaging@19: when @0.16: 
            required because py-wheel depends on python+ctypes 
            required because py-wheel depends on python@3.7: when @0.38: 
            required because re2c depends on python@3.7: when @3.1 
              required because ninja depends on re2c@0.11.3: when +re2c 
                required because meson depends on ninja@1.8.2: when @0.62.0: 
            required because meson depends on python@3.5: 
            required because meson depends on python@3.6: when @0.57.0: 
            required because meson depends on python@3.7: when @0.62.0: 
            required because py-cython depends on python@:3.13 
              required because py-numpy depends on py-cython@0.29.34: when @1.26: 
              required because py-numpy depends on py-cython@3.0.6: when @2: 
            required because py-flit-core depends on python@2.7,3.4: 
              required because py-packaging depends on py-flit-core@3.3: when @22: 
            required because py-flit-core depends on python@3.4: when @3: 
            required because py-flit-core depends on python@3.6: when @3.4: 
            required because py-pip depends on python@3.7: when @22: 
              required because py-numpy depends on py-pip@23.1: when @1.26: 
            required because py-pip depends on python@3.8: when @24.1: 
            required because py-setuptools depends on python@3.6: when @51: 
            required because py-setuptools depends on python@3.7: when @59.7: 
            required because py-setuptools depends on python@3.9: when @75.4: 
            required because py-numpy depends on py-cython@0.29.34: when @1.26: 
            required because py-numpy depends on py-cython@3.0.6: when @2: 
     7. Cannot satisfy 'python@3.8:' and 'python@3.11.7
        required because py-pip depends on python@3.8: when @24.1: 
          required because py-numpy depends on py-pip@23.1: when @1.26: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
     8. Cannot satisfy 'python@3.8:' and 'python@3.11.7
        required because platoengine depends on python@3.8: when +expy 
          required because platoanalyze depends on platoengine+esp when +esp 
            required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
          required because platoanalyze depends on platoengine+geometry when +geometry 
          required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
          required because platoanalyze depends on platoengine+expy when +python 
          required because platoanalyze depends on platoengine+expy when +verificationtests 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
     9. Cannot satisfy 'python@3.7:' and 'python@3.11.7
        required because re2c depends on python@3.7: when @3.1 
          required because ninja depends on re2c@0.11.3: when +re2c 
            required because meson depends on ninja@1.8.2: when @0.62.0: 
              required because py-meson-python depends on meson@0.62: 
                required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
              required because py-meson-python depends on meson@0.63.3: when @0.11: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
    10. Cannot satisfy 'python@3.7:' and 'python@3.11.7
        required because py-wheel depends on python@3.7: when @0.38: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
    11. Cannot satisfy 'python@3.7:' and 'python@3.11.7
        required because py-setuptools depends on python@3.7: when @59.7: 
          required because py-pyproject-metadata depends on py-setuptools@42: 
            required because py-meson-python depends on py-pyproject-metadata@0.5: 
              required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
            required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
            required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
          required because meson depends on py-setuptools@42: when @0.62.0: 
            required because py-meson-python depends on meson@0.62: 
            required because py-meson-python depends on meson@0.63.3: when @0.11: 
          required because py-cython depends on py-setuptools@66: when ^python@3.12: 
            required because esp depends on python@3.8: when @121Lin 
            required because platoanalyze depends on python@3.11.7 when +python 
              required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
            required because platoengine depends on python@3.8: when +expy 
              required because platoanalyze depends on platoengine+esp when +esp 
              required because platoanalyze depends on platoengine+geometry when +geometry 
              required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
              required because platoanalyze depends on platoengine+expy when +python 
              required because platoanalyze depends on platoengine+expy when +verificationtests 
            required because py-numpy depends on python@3.10:3.13 when @2.1: 
            required because py-packaging depends on python@3.7: when @22: 
              required because py-pyproject-metadata depends on py-packaging@19: 
              required because py-meson-python depends on py-packaging@19: when @0.16: 
            required because py-wheel depends on python+ctypes 
            required because py-wheel depends on python@3.7: when @0.38: 
            required because re2c depends on python@3.7: when @3.1 
              required because ninja depends on re2c@0.11.3: when +re2c 
                required because meson depends on ninja@1.8.2: when @0.62.0: 
            required because meson depends on python@3.5: 
            required because meson depends on python@3.6: when @0.57.0: 
            required because meson depends on python@3.7: when @0.62.0: 
            required because py-cython depends on python@:3.13 
              required because py-numpy depends on py-cython@0.29.34: when @1.26: 
              required because py-numpy depends on py-cython@3.0.6: when @2: 
            required because py-flit-core depends on python@2.7,3.4: 
              required because py-packaging depends on py-flit-core@3.3: when @22: 
            required because py-flit-core depends on python@3.4: when @3: 
            required because py-flit-core depends on python@3.6: when @3.4: 
            required because py-pip depends on python@3.7: when @22: 
              required because py-numpy depends on py-pip@23.1: when @1.26: 
            required because py-pip depends on python@3.8: when @24.1: 
            required because py-setuptools depends on python@3.6: when @51: 
            required because py-setuptools depends on python@3.8: when @68.1: 
            required because py-setuptools depends on python@3.9: when @75.4: 
            required because py-numpy depends on py-cython@0.29.34: when @1.26: 
            required because py-numpy depends on py-cython@3.0.6: when @2: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
    12. Cannot satisfy 'python@3.7:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because py-pip depends on python@3.7: when @22: 
          required because py-numpy depends on py-pip@23.1: when @1.26: 
    13. Cannot satisfy 'python@3.7:' and 'python@3.11.7
        required because py-packaging depends on python@3.7: when @22: 
          required because py-pyproject-metadata depends on py-packaging@19: 
            required because py-meson-python depends on py-pyproject-metadata@0.5: 
              required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
            required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
            required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
          required because py-meson-python depends on py-packaging@19: when @0.16: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
    14. Cannot satisfy 'python@3.7:' and 'python@3.11.7
        required because meson depends on python@3.7: when @0.62.0: 
          required because py-meson-python depends on meson@0.62: 
            required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
          required because py-meson-python depends on meson@0.63.3: when @0.11: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
    15. Cannot satisfy 'python@3.6:' and 'python@3.11.7
        required because py-setuptools depends on python@3.6: when @51: 
          required because py-pyproject-metadata depends on py-setuptools@42: 
            required because py-meson-python depends on py-pyproject-metadata@0.5: 
              required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
            required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
            required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
          required because meson depends on py-setuptools@42: when @0.62.0: 
            required because py-meson-python depends on meson@0.62: 
            required because py-meson-python depends on meson@0.63.3: when @0.11: 
          required because py-cython depends on py-setuptools@66: when ^python@3.12: 
            required because esp depends on python@3.8: when @121Lin 
            required because platoanalyze depends on python@3.11.7 when +python 
              required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
            required because platoengine depends on python@3.8: when +expy 
              required because platoanalyze depends on platoengine+esp when +esp 
              required because platoanalyze depends on platoengine+geometry when +geometry 
              required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
              required because platoanalyze depends on platoengine+expy when +python 
              required because platoanalyze depends on platoengine+expy when +verificationtests 
            required because py-numpy depends on python@3.10:3.13 when @2.1: 
            required because py-packaging depends on python@3.7: when @22: 
              required because py-pyproject-metadata depends on py-packaging@19: 
              required because py-meson-python depends on py-packaging@19: when @0.16: 
            required because py-wheel depends on python+ctypes 
            required because py-wheel depends on python@3.7: when @0.38: 
            required because re2c depends on python@3.7: when @3.1 
              required because ninja depends on re2c@0.11.3: when +re2c 
                required because meson depends on ninja@1.8.2: when @0.62.0: 
            required because meson depends on python@3.5: 
            required because meson depends on python@3.6: when @0.57.0: 
            required because meson depends on python@3.7: when @0.62.0: 
            required because py-cython depends on python@:3.13 
              required because py-numpy depends on py-cython@0.29.34: when @1.26: 
              required because py-numpy depends on py-cython@3.0.6: when @2: 
            required because py-flit-core depends on python@2.7,3.4: 
              required because py-packaging depends on py-flit-core@3.3: when @22: 
            required because py-flit-core depends on python@3.4: when @3: 
            required because py-flit-core depends on python@3.6: when @3.4: 
            required because py-pip depends on python@3.7: when @22: 
              required because py-numpy depends on py-pip@23.1: when @1.26: 
            required because py-pip depends on python@3.8: when @24.1: 
            required because py-setuptools depends on python@3.7: when @59.7: 
            required because py-setuptools depends on python@3.8: when @68.1: 
            required because py-setuptools depends on python@3.9: when @75.4: 
            required because py-numpy depends on py-cython@0.29.34: when @1.26: 
            required because py-numpy depends on py-cython@3.0.6: when @2: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
    16. Cannot satisfy 'python@3.6:' and 'python@3.11.7
        required because py-flit-core depends on python@3.6: when @3.4: 
          required because py-packaging depends on py-flit-core@3.3: when @22: 
            required because py-pyproject-metadata depends on py-packaging@19: 
              required because py-meson-python depends on py-pyproject-metadata@0.5: 
                required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
              required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
              required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
            required because py-meson-python depends on py-packaging@19: when @0.16: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
    17. Cannot satisfy 'python@3.6:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because meson depends on python@3.6: when @0.57.0: 
          required because py-meson-python depends on meson@0.62: 
            required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
          required because py-meson-python depends on meson@0.63.3: when @0.11: 
    18. Cannot satisfy 'python@3.5:' and 'python@3.11.7
        required because meson depends on python@3.5: 
          required because py-meson-python depends on meson@0.62: 
            required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
          required because py-meson-python depends on meson@0.63.3: when @0.11: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
    19. Cannot satisfy 'python@3.4:' and 'python@3.11.7
        required because py-flit-core depends on python@3.4: when @3: 
          required because py-packaging depends on py-flit-core@3.3: when @22: 
            required because py-pyproject-metadata depends on py-packaging@19: 
              required because py-meson-python depends on py-pyproject-metadata@0.5: 
                required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
              required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
              required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
            required because py-meson-python depends on py-packaging@19: when @0.16: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
    20. Cannot satisfy 'python@3.10:3.13' and 'python@3.11.7
        required because py-numpy depends on python@3.10:3.13 when @2.1: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
    21. Cannot satisfy 'python@2.7,3.4:' and 'python@3.11.7
        required because py-flit-core depends on python@2.7,3.4: 
          required because py-packaging depends on py-flit-core@3.3: when @22: 
            required because py-pyproject-metadata depends on py-packaging@19: 
              required because py-meson-python depends on py-pyproject-metadata@0.5: 
                required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
              required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
              required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
            required because py-meson-python depends on py-packaging@19: when @0.16: 
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
+ return 1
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
==> Error: failed to concretize `morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int` for the following reasons:
     1. Cannot satisfy 'python@3.11.7'
     2. Cannot satisfy 'python@3.11.7'
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
     3. Cannot satisfy 'python@:3.13' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because py-cython depends on python@:3.13 
          required because py-numpy depends on py-cython@0.29.34: when @1.26: 
          required because py-numpy depends on py-cython@3.0.6: when @2: 
     4. Cannot satisfy 'python@3.9:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because py-setuptools depends on python@3.9: when @75.4: 
          required because py-pyproject-metadata depends on py-setuptools@42: 
            required because py-meson-python depends on py-pyproject-metadata@0.5: 
              required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
            required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
            required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
          required because meson depends on py-setuptools@42: when @0.62.0: 
            required because py-meson-python depends on meson@0.62: 
            required because py-meson-python depends on meson@0.63.3: when @0.11: 
          required because py-cython depends on py-setuptools@66: when ^python@3.12: 
            required because esp depends on python@3.8: when @121Lin 
            required because platoanalyze depends on python@3.11.7 when +python 
              required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
            required because platoengine depends on python@3.8: when +expy 
              required because platoanalyze depends on platoengine+esp when +esp 
              required because platoanalyze depends on platoengine+geometry when +geometry 
              required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
              required because platoanalyze depends on platoengine+expy when +python 
              required because platoanalyze depends on platoengine+expy when +verificationtests 
            required because py-numpy depends on python@3.10:3.13 when @2.1: 
            required because py-packaging depends on python@3.7: when @22: 
              required because py-pyproject-metadata depends on py-packaging@19: 
              required because py-meson-python depends on py-packaging@19: when @0.16: 
            required because py-wheel depends on python+ctypes 
            required because py-wheel depends on python@3.7: when @0.38: 
            required because re2c depends on python@3.7: when @3.1 
              required because ninja depends on re2c@0.11.3: when +re2c 
                required because meson depends on ninja@1.8.2: when @0.62.0: 
            required because meson depends on python@3.5: 
            required because meson depends on python@3.6: when @0.57.0: 
            required because meson depends on python@3.7: when @0.62.0: 
            required because py-cython depends on python@:3.13 
              required because py-numpy depends on py-cython@0.29.34: when @1.26: 
              required because py-numpy depends on py-cython@3.0.6: when @2: 
            required because py-flit-core depends on python@2.7,3.4: 
              required because py-packaging depends on py-flit-core@3.3: when @22: 
            required because py-flit-core depends on python@3.4: when @3: 
            required because py-flit-core depends on python@3.6: when @3.4: 
            required because py-pip depends on python@3.7: when @22: 
              required because py-numpy depends on py-pip@23.1: when @1.26: 
            required because py-pip depends on python@3.8: when @24.1: 
            required because py-setuptools depends on python@3.6: when @51: 
            required because py-setuptools depends on python@3.7: when @59.7: 
            required because py-setuptools depends on python@3.8: when @68.1: 
            required because py-numpy depends on py-cython@0.29.34: when @1.26: 
            required because py-numpy depends on py-cython@3.0.6: when @2: 
     5. Cannot satisfy 'python@3.8:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because esp depends on python@3.8: when @121Lin 
     6. Cannot satisfy 'python@3.8:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because py-setuptools depends on python@3.8: when @68.1: 
          required because py-pyproject-metadata depends on py-setuptools@42: 
            required because py-meson-python depends on py-pyproject-metadata@0.5: 
              required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
            required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
            required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
          required because meson depends on py-setuptools@42: when @0.62.0: 
            required because py-meson-python depends on meson@0.62: 
            required because py-meson-python depends on meson@0.63.3: when @0.11: 
          required because py-cython depends on py-setuptools@66: when ^python@3.12: 
            required because esp depends on python@3.8: when @121Lin 
            required because platoanalyze depends on python@3.11.7 when +python 
              required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
            required because platoengine depends on python@3.8: when +expy 
              required because platoanalyze depends on platoengine+esp when +esp 
              required because platoanalyze depends on platoengine+geometry when +geometry 
              required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
              required because platoanalyze depends on platoengine+expy when +python 
              required because platoanalyze depends on platoengine+expy when +verificationtests 
            required because py-numpy depends on python@3.10:3.13 when @2.1: 
            required because py-packaging depends on python@3.7: when @22: 
              required because py-pyproject-metadata depends on py-packaging@19: 
              required because py-meson-python depends on py-packaging@19: when @0.16: 
            required because py-wheel depends on python+ctypes 
            required because py-wheel depends on python@3.7: when @0.38: 
            required because re2c depends on python@3.7: when @3.1 
              required because ninja depends on re2c@0.11.3: when +re2c 
                required because meson depends on ninja@1.8.2: when @0.62.0: 
            required because meson depends on python@3.5: 
            required because meson depends on python@3.6: when @0.57.0: 
            required because meson depends on python@3.7: when @0.62.0: 
            required because py-cython depends on python@:3.13 
              required because py-numpy depends on py-cython@0.29.34: when @1.26: 
              required because py-numpy depends on py-cython@3.0.6: when @2: 
            required because py-flit-core depends on python@2.7,3.4: 
              required because py-packaging depends on py-flit-core@3.3: when @22: 
            required because py-flit-core depends on python@3.4: when @3: 
            required because py-flit-core depends on python@3.6: when @3.4: 
            required because py-pip depends on python@3.7: when @22: 
              required because py-numpy depends on py-pip@23.1: when @1.26: 
            required because py-pip depends on python@3.8: when @24.1: 
            required because py-setuptools depends on python@3.6: when @51: 
            required because py-setuptools depends on python@3.7: when @59.7: 
            required because py-setuptools depends on python@3.9: when @75.4: 
            required because py-numpy depends on py-cython@0.29.34: when @1.26: 
            required because py-numpy depends on py-cython@3.0.6: when @2: 
     7. Cannot satisfy 'python@3.8:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because py-pip depends on python@3.8: when @24.1: 
          required because py-numpy depends on py-pip@23.1: when @1.26: 
     8. Cannot satisfy 'python@3.8:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because platoengine depends on python@3.8: when +expy 
          required because platoanalyze depends on platoengine+esp when +esp 
            required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
          required because platoanalyze depends on platoengine+geometry when +geometry 
          required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
          required because platoanalyze depends on platoengine+expy when +python 
          required because platoanalyze depends on platoengine+expy when +verificationtests 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
     9. Cannot satisfy 'python@3.7:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because re2c depends on python@3.7: when @3.1 
          required because ninja depends on re2c@0.11.3: when +re2c 
            required because meson depends on ninja@1.8.2: when @0.62.0: 
              required because py-meson-python depends on meson@0.62: 
                required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
              required because py-meson-python depends on meson@0.63.3: when @0.11: 
    10. Cannot satisfy 'python@3.7:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because py-wheel depends on python@3.7: when @0.38: 
    11. Cannot satisfy 'python@3.7:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because py-setuptools depends on python@3.7: when @59.7: 
          required because py-pyproject-metadata depends on py-setuptools@42: 
            required because py-meson-python depends on py-pyproject-metadata@0.5: 
              required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
            required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
            required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
          required because meson depends on py-setuptools@42: when @0.62.0: 
            required because py-meson-python depends on meson@0.62: 
            required because py-meson-python depends on meson@0.63.3: when @0.11: 
          required because py-cython depends on py-setuptools@66: when ^python@3.12: 
            required because esp depends on python@3.8: when @121Lin 
            required because platoanalyze depends on python@3.11.7 when +python 
              required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
            required because platoengine depends on python@3.8: when +expy 
              required because platoanalyze depends on platoengine+esp when +esp 
              required because platoanalyze depends on platoengine+geometry when +geometry 
              required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
              required because platoanalyze depends on platoengine+expy when +python 
              required because platoanalyze depends on platoengine+expy when +verificationtests 
            required because py-numpy depends on python@3.10:3.13 when @2.1: 
            required because py-packaging depends on python@3.7: when @22: 
              required because py-pyproject-metadata depends on py-packaging@19: 
              required because py-meson-python depends on py-packaging@19: when @0.16: 
            required because py-wheel depends on python+ctypes 
            required because py-wheel depends on python@3.7: when @0.38: 
            required because re2c depends on python@3.7: when @3.1 
              required because ninja depends on re2c@0.11.3: when +re2c 
                required because meson depends on ninja@1.8.2: when @0.62.0: 
            required because meson depends on python@3.5: 
            required because meson depends on python@3.6: when @0.57.0: 
            required because meson depends on python@3.7: when @0.62.0: 
            required because py-cython depends on python@:3.13 
              required because py-numpy depends on py-cython@0.29.34: when @1.26: 
              required because py-numpy depends on py-cython@3.0.6: when @2: 
            required because py-flit-core depends on python@2.7,3.4: 
              required because py-packaging depends on py-flit-core@3.3: when @22: 
            required because py-flit-core depends on python@3.4: when @3: 
            required because py-flit-core depends on python@3.6: when @3.4: 
            required because py-pip depends on python@3.7: when @22: 
              required because py-numpy depends on py-pip@23.1: when @1.26: 
            required because py-pip depends on python@3.8: when @24.1: 
            required because py-setuptools depends on python@3.6: when @51: 
            required because py-setuptools depends on python@3.8: when @68.1: 
            required because py-setuptools depends on python@3.9: when @75.4: 
            required because py-numpy depends on py-cython@0.29.34: when @1.26: 
            required because py-numpy depends on py-cython@3.0.6: when @2: 
    12. Cannot satisfy 'python@3.7:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because py-pip depends on python@3.7: when @22: 
          required because py-numpy depends on py-pip@23.1: when @1.26: 
    13. Cannot satisfy 'python@3.7:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because py-packaging depends on python@3.7: when @22: 
          required because py-pyproject-metadata depends on py-packaging@19: 
            required because py-meson-python depends on py-pyproject-metadata@0.5: 
              required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
            required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
            required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
          required because py-meson-python depends on py-packaging@19: when @0.16: 
    14. Cannot satisfy 'python@3.7:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because meson depends on python@3.7: when @0.62.0: 
          required because py-meson-python depends on meson@0.62: 
            required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
          required because py-meson-python depends on meson@0.63.3: when @0.11: 
    15. Cannot satisfy 'python@3.6:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because py-setuptools depends on python@3.6: when @51: 
          required because py-pyproject-metadata depends on py-setuptools@42: 
            required because py-meson-python depends on py-pyproject-metadata@0.5: 
              required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
            required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
            required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
          required because meson depends on py-setuptools@42: when @0.62.0: 
            required because py-meson-python depends on meson@0.62: 
            required because py-meson-python depends on meson@0.63.3: when @0.11: 
          required because py-cython depends on py-setuptools@66: when ^python@3.12: 
            required because esp depends on python@3.8: when @121Lin 
            required because platoanalyze depends on python@3.11.7 when +python 
              required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
            required because platoengine depends on python@3.8: when +expy 
              required because platoanalyze depends on platoengine+esp when +esp 
              required because platoanalyze depends on platoengine+geometry when +geometry 
              required because platoanalyze depends on platoengine+analyze_tests when +mpmd 
              required because platoanalyze depends on platoengine+expy when +python 
              required because platoanalyze depends on platoengine+expy when +verificationtests 
            required because py-numpy depends on python@3.10:3.13 when @2.1: 
            required because py-packaging depends on python@3.7: when @22: 
              required because py-pyproject-metadata depends on py-packaging@19: 
              required because py-meson-python depends on py-packaging@19: when @0.16: 
            required because py-wheel depends on python+ctypes 
            required because py-wheel depends on python@3.7: when @0.38: 
            required because re2c depends on python@3.7: when @3.1 
              required because ninja depends on re2c@0.11.3: when +re2c 
                required because meson depends on ninja@1.8.2: when @0.62.0: 
            required because meson depends on python@3.5: 
            required because meson depends on python@3.6: when @0.57.0: 
            required because meson depends on python@3.7: when @0.62.0: 
            required because py-cython depends on python@:3.13 
              required because py-numpy depends on py-cython@0.29.34: when @1.26: 
              required because py-numpy depends on py-cython@3.0.6: when @2: 
            required because py-flit-core depends on python@2.7,3.4: 
              required because py-packaging depends on py-flit-core@3.3: when @22: 
            required because py-flit-core depends on python@3.4: when @3: 
            required because py-flit-core depends on python@3.6: when @3.4: 
            required because py-pip depends on python@3.7: when @22: 
              required because py-numpy depends on py-pip@23.1: when @1.26: 
            required because py-pip depends on python@3.8: when @24.1: 
            required because py-setuptools depends on python@3.7: when @59.7: 
            required because py-setuptools depends on python@3.8: when @68.1: 
            required because py-setuptools depends on python@3.9: when @75.4: 
            required because py-numpy depends on py-cython@0.29.34: when @1.26: 
            required because py-numpy depends on py-cython@3.0.6: when @2: 
    16. Cannot satisfy 'python@3.6:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because py-flit-core depends on python@3.6: when @3.4: 
          required because py-packaging depends on py-flit-core@3.3: when @22: 
            required because py-pyproject-metadata depends on py-packaging@19: 
              required because py-meson-python depends on py-pyproject-metadata@0.5: 
                required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
              required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
              required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
            required because py-meson-python depends on py-packaging@19: when @0.16: 
    17. Cannot satisfy 'python@3.6:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because meson depends on python@3.6: when @0.57.0: 
          required because py-meson-python depends on meson@0.62: 
            required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
          required because py-meson-python depends on meson@0.63.3: when @0.11: 
    18. Cannot satisfy 'python@3.5:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because meson depends on python@3.5: 
          required because py-meson-python depends on meson@0.62: 
            required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
          required because py-meson-python depends on meson@0.63.3: when @0.11: 
    19. Cannot satisfy 'python@3.4:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because py-flit-core depends on python@3.4: when @3: 
          required because py-packaging depends on py-flit-core@3.3: when @22: 
            required because py-pyproject-metadata depends on py-packaging@19: 
              required because py-meson-python depends on py-pyproject-metadata@0.5: 
                required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
              required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
              required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
            required because py-meson-python depends on py-packaging@19: when @0.16: 
    20. Cannot satisfy 'python@3.10:3.13' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because py-numpy depends on python@3.10:3.13 when @2.1: 
    21. Cannot satisfy 'python@2.7,3.4:' and 'python@3.11.7
        required because platoanalyze depends on python@3.11.7 when +python 
          required because morphormtests@main+cuda+hex ^cuda@11.6 ^netlib-lapack ^openblas ^platoanalyze@develop+amgx+cuda+enginemesh+esp+geometry+hex+mpmd+python+tacho+tpetra ^platoengine@develop+analyze_tests+cuda+esp+expy+geometry+ipopt+platoproxy+platostatics+prune+stk+unit_testing~xtk ^trilinos+chaco+cuda+exodus+intrepid~mumps+shards+wrapper gotype=int requested explicitly 
        required because py-flit-core depends on python@2.7,3.4: 
          required because py-packaging depends on py-flit-core@3.3: when @22: 
            required because py-pyproject-metadata depends on py-packaging@19: 
              required because py-meson-python depends on py-pyproject-metadata@0.5: 
                required because py-numpy depends on py-meson-python@0.15: when @1.26.4: 
              required because py-meson-python depends on py-pyproject-metadata@0.6.1: when @0.12: 
              required because py-meson-python depends on py-pyproject-metadata@0.7.1: when @0.13: 
            required because py-meson-python depends on py-packaging@19: when @0.16: 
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
