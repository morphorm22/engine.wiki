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
+++ '[' -f /proc/1286873/exe ']'
++++ readlink /proc/1286873/exe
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
+ echo '{"schemaVersion":1,"label":"Today is","message":"Thu Jan  9 01:05:25 AM MST 2025","color":"blue"}'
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
 -   rh3d3ml  morphormtests@main%gcc@13.3.0+analyze_tests~cuda+esp+hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu24.04-cascadelake
 -   u375bfb      ^cmake@3.31.2%gcc@13.3.0~doc+ncurses+ownlibs~qtgui build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu24.04-cascadelake
 -   hxacoue          ^curl@8.11.1%gcc@13.3.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu24.04-cascadelake
 -   uuvpxfn              ^nghttp2@1.64.0%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ihujcy2                  ^diffutils@3.10%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   t47xljp              ^openssl@3.4.0%gcc@13.3.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu24.04-cascadelake
 -   5qt7u6d                  ^ca-certificates-mozilla@2023-05-30%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   mg2kbcz          ^ncurses@6.5%gcc@13.3.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu24.04-cascadelake
 -   x2gdd7s          ^zlib-ng@2.2.3%gcc@13.3.0+compat~new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   3ano4g7      ^esp@121Lin%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   5s3ryvm          ^python@3.11.7%gcc@13.3.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu24.04-cascadelake
 -   5idlvj4              ^bzip2@1.0.8%gcc@13.3.0~debug~pic+shared build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   jvwyfrt              ^expat@2.6.4%gcc@13.3.0+libbsd build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ju6geje                  ^libbsd@0.12.2%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   clzr2xr                      ^libmd@1.0.4%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   knnhhsa              ^gdbm@1.23%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   gv7nyml              ^gettext@0.23.1%gcc@13.3.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   7rzijy6                  ^libiconv@1.17%gcc@13.3.0 build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   yyfgcsi                  ^libxml2@2.13.5%gcc@13.3.0~http+pic~python+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   nx3eevr                  ^tar@1.35%gcc@13.3.0 build_system=autotools zip=pigz arch=linux-ubuntu24.04-cascadelake
 -   3xrtixb                      ^pigz@2.8%gcc@13.3.0 build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   bo7bthq              ^libffi@3.4.6%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   msltbg4              ^libxcrypt@4.4.35%gcc@13.3.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu24.04-cascadelake
 -   5mcoi2u              ^readline@8.2%gcc@13.3.0 build_system=autotools patches=1ea4349,24f587b,3d9885e,5911a5b,622ba38,6c8adf8,758e2ec,79572ee,a177edc,bbf97f1,c7b45ff,e0013d9,e065038 arch=linux-ubuntu24.04-cascadelake
 -   tuem2ji              ^sqlite@3.46.0%gcc@13.3.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   jfh2rwi              ^util-linux-uuid@2.40.2%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ttazwf2              ^xz@5.4.6%gcc@13.3.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   fl2y33t      ^gcc-runtime@13.3.0%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
[e]  k5mbueh      ^glibc@2.39%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   oiihpzb      ^gmake@4.4.1%gcc@13.3.0~guile build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   umowyp6      ^hdf5@1.12.2%gcc@13.3.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make patches=f42732a arch=linux-ubuntu24.04-cascadelake
 -   s6xacc7          ^openmpi@5.0.6%gcc@13.3.0+atomics~cuda~debug~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~lustre~memchecker~openshmem~romio+rsh~static~two_level_namespace+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu24.04-cascadelake
 -   xpmb54u              ^autoconf@2.72%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   nse6neo                  ^m4@1.4.19%gcc@13.3.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu24.04-cascadelake
 -   glv3bzw                      ^libsigsegv@2.14%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   j2spmc3              ^automake@1.16.5%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   c24vg2o              ^hwloc@2.11.1%gcc@13.3.0~cairo~cuda~gl~level_zero~libudev+libxml2~nvml~opencl+pci~rocm build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   btyi4cr                  ^libpciaccess@0.17%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   u3yvost                      ^util-macros@1.20.1%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   q56y2pq              ^libevent@2.1.12%gcc@13.3.0+openssl build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   psns2gb              ^libtool@2.4.7%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   qauki7j                  ^findutils@4.10.0%gcc@13.3.0 build_system=autotools patches=440b954 arch=linux-ubuntu24.04-cascadelake
 -   ozczmnz              ^numactl@2.0.18%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   jvlfflp              ^openssh@9.9p1%gcc@13.3.0+gssapi build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   yuck6pq                  ^krb5@1.21.3%gcc@13.3.0+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   4yd4umv                      ^bison@3.8.2%gcc@13.3.0~color build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   sfjqjch                  ^libedit@3.1-20240808%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   tr7tumx              ^perl@5.40.0%gcc@13.3.0+cpanm+opcode+open+shared+threads build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   7pbovoc                  ^berkeley-db@18.1.40%gcc@13.3.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu24.04-cascadelake
 -   wbfbafr              ^pmix@5.0.5%gcc@13.3.0~munge~python build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   s24xwef          ^pkgconf@2.3.0%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   i6xdaje      ^numdiff@5.9.0%gcc@13.3.0~gmp~nls build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   qtzjptw      ^platoanalyze@develop%gcc@13.3.0~amgx~cuda~debug+enginemesh+epetra+esp+geometry+helmholtz+hex~ipo+meshmap+mpmd~omega-h~openmp+parallel+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu24.04-cascadelake
 -   ufxdw7o          ^arborx@v1.1%gcc@13.3.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu24.04-cascadelake
 -   cwc6yfh          ^netlib-lapack@3.12.0%gcc@13.3.0~external-blas~ipo+lapacke+pic+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   mdi5owt          ^trilinos@15.0.0%gcc@13.3.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex~cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cxxstd=17 generator=make gotype=int arch=linux-ubuntu24.04-cascadelake
 -   2d4wdpz              ^cgns@4.4.0%gcc@13.3.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   ie45eza              ^matio@1.5.26%gcc@13.3.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   p4c4src              ^metis@5.1.0%gcc@13.3.0~gdb~int64~ipo~no_warning~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu24.04-cascadelake
 -   zjcd6rb              ^netcdf-c@4.9.2%gcc@13.3.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu24.04-cascadelake
 -   sxklcr2                  ^c-blosc@1.21.5%gcc@13.3.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   oq6dqea                      ^lz4@1.10.0%gcc@13.3.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   ohgthxu                      ^snappy@1.2.1%gcc@13.3.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   zencesk                  ^libaec@1.0.6%gcc@13.3.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   fb3sht3                  ^zstd@1.5.6%gcc@13.3.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   3r3ob7u              ^openblas@0.3.28%gcc@13.3.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile patches=d0b9276 symbol_suffix=none threads=none arch=linux-ubuntu24.04-cascadelake
 -   j7dxq4h              ^parallel-netcdf@1.14.0%gcc@13.3.0~burstbuffer+cxx~examples+fortran+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   okfaqfo              ^parmetis@4.0.3%gcc@13.3.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu24.04-cascadelake
 -   gu4egx4              ^zlib@1.3.1%gcc@13.3.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   l35nke2      ^platoengine@develop%gcc@13.3.0~albany_tests+analyze_tests~cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu24.04-cascadelake
 -   fdvfbab          ^boost@1.86.0%gcc@13.3.0~atomic~charconv~chrono~clanglibcpp~cobalt~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~url~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu24.04-cascadelake
 -   f7rzo7g          ^googletest@1.15.2%gcc@13.3.0~absl+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=14 generator=make arch=linux-ubuntu24.04-cascadelake
 -   yqa3t7n          ^ipopt@3.14.5%gcc@13.3.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   dyi6hei              ^Tpmumps@3.0.4%gcc@13.3.0+metis build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   36gjw6t          ^jsoncpp@1.9.6%gcc@13.3.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   xprqjow          ^nlopt@2.9.1%gcc@13.3.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   ibwnr4m              ^python-venv@1.0%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   fihf4t2              ^swig@4.1.1%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   hlnazxm                  ^pcre2@10.44%gcc@13.3.0~jit+multibyte+pic build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   3usiso2          ^py-numpy@2.2.0%gcc@13.3.0 build_system=python_pip patches=873745d arch=linux-ubuntu24.04-cascadelake
 -   cfuk3nc              ^py-cython@3.0.11%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   skzqc7e                  ^py-setuptools@69.2.0%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   fugeeht              ^py-meson-python@0.16.0%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   xrnzdqi                  ^meson@1.5.1%gcc@13.3.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu24.04-cascadelake
 -   qrawoy5                      ^ninja@1.12.1%gcc@13.3.0+re2c build_system=generic patches=93f4bb3 arch=linux-ubuntu24.04-cascadelake
 -   5p7qnvk                          ^re2c@3.1%gcc@13.3.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   esemrmw                  ^py-packaging@24.2%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   z6flz22                      ^py-flit-core@3.9.0%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   nt2rqo6                  ^py-pyproject-metadata@0.7.1%gcc@13.3.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   4ysjyzy              ^py-pip@24.3.1%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   tugoohk              ^py-wheel@0.41.2%gcc@13.3.0 build_system=generic arch=linux-ubuntu24.04-cascadelake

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
  Stage: 0.00s.  Install: 0.03s.  Post-install: 0.05s.  Total: 0.09s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gcc-runtime-13.3.0-fl2y33t5tft3saiqwevib3k5jqrxs64e
==> Installing ca-certificates-mozilla-2023-05-30-5qt7u6dg6skmqqtrn4wujs3srn2o3fpq [3/91]
==> No binary for ca-certificates-mozilla-2023-05-30-5qt7u6dg6skmqqtrn4wujs3srn2o3fpq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-5qt7u6dg6skmqqtrn4wujs3srn2o3fpq
  Stage: 0.62s.  Install: 0.00s.  Post-install: 0.00s.  Total: 0.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/ca-certificates-mozilla-2023-05-30-5qt7u6dg6skmqqtrn4wujs3srn2o3fpq
==> Installing boost-1.86.0-fdvfbabo2nadzncflfpqnukfjvjxjxr7 [4/91]
==> No binary for boost-1.86.0-fdvfbabo2nadzncflfpqnukfjvjxjxr7 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/1b/1bed88e40401b2cb7a1f76d4bab499e352fa4d0c5f31c0dbae64e24d34d7513b.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.86.0-fdvfbabo2nadzncflfpqnukfjvjxjxr7
  Stage: 40.63s.  Install: 1m 2.94s.  Post-install: 2.08s.  Total: 1m 45.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-1.86.0-fdvfbabo2nadzncflfpqnukfjvjxjxr7
==> Installing gmake-4.4.1-oiihpzbfgjxr5jcjxyt352tqzbtetiix [5/91]
==> No binary for gmake-4.4.1-oiihpzbfgjxr5jcjxyt352tqzbtetiix found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-oiihpzbfgjxr5jcjxyt352tqzbtetiix
  Stage: 6.03s.  Install: 9.02s.  Post-install: 0.01s.  Total: 15.08s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gmake-4.4.1-oiihpzbfgjxr5jcjxyt352tqzbtetiix
==> Installing openblas-0.3.28-3r3ob7umzlgiggxo2iampego2a3da5bv [6/91]
==> No binary for openblas-0.3.28-3r3ob7umzlgiggxo2iampego2a3da5bv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f1/f1003466ad074e9b0c8d421a204121100b0751c96fc6fcf3d1456bd12f8a00a1.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/openblas/openblas-0.3.28-thread-buffer.patch
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.28-3r3ob7umzlgiggxo2iampego2a3da5bv
  Stage: 6.01s.  Edit: 0.00s.  Build: 3m 9.82s.  Install: 1.56s.  Post-install: 0.09s.  Total: 3m 17.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openblas-0.3.28-3r3ob7umzlgiggxo2iampego2a3da5bv
==> Installing xz-5.4.6-ttazwf26tprodht7guio6addywdnjjym [7/91]
==> No binary for xz-5.4.6-ttazwf26tprodht7guio6addywdnjjym found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/91/913851b274e8e1d31781ec949f1c23e8dbcf0ecf6e73a2436dc21769dd3e6f49.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-ttazwf26tprodht7guio6addywdnjjym
  Stage: 1.54s.  Autoreconf: 0.00s.  Configure: 4.76s.  Build: 2.76s.  Install: 0.75s.  Post-install: 0.05s.  Total: 9.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/xz-5.4.6-ttazwf26tprodht7guio6addywdnjjym
==> Installing lz4-1.10.0-oq6dqeampehqevkne2tnwctw74wurlod [8/91]
==> No binary for lz4-1.10.0-oq6dqeampehqevkne2tnwctw74wurlod found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/53/537512904744b35e232912055ccf8ec66d768639ff3abe5788d90d792ec5f48b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.10.0-oq6dqeampehqevkne2tnwctw74wurlod
  Stage: 0.54s.  Edit: 0.00s.  Build: 7.39s.  Install: 0.06s.  Post-install: 0.01s.  Total: 8.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/lz4-1.10.0-oq6dqeampehqevkne2tnwctw74wurlod
==> Installing zlib-ng-2.2.3-x2gdd7s4ww3fe4vwfqt4jd3bwbc6rggm [9/91]
==> No binary for zlib-ng-2.2.3-x2gdd7s4ww3fe4vwfqt4jd3bwbc6rggm found: installing from source
==> Fetching https://github.com/zlib-ng/zlib-ng/archive/2.2.3.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.2.3-x2gdd7s4ww3fe4vwfqt4jd3bwbc6rggm
  Stage: 2.36s.  Autoreconf: 0.00s.  Configure: 2.38s.  Build: 1.09s.  Install: 0.07s.  Post-install: 0.01s.  Total: 5.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zlib-ng-2.2.3-x2gdd7s4ww3fe4vwfqt4jd3bwbc6rggm
==> Installing libmd-1.0.4-clzr2xr2zttp5q572iuvbdftp4oekz53 [10/91]
==> No binary for libmd-1.0.4-clzr2xr2zttp5q572iuvbdftp4oekz53 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-clzr2xr2zttp5q572iuvbdftp4oekz53
  Stage: 0.51s.  Autoreconf: 0.00s.  Configure: 2.10s.  Build: 0.51s.  Install: 0.12s.  Post-install: 0.01s.  Total: 3.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libmd-1.0.4-clzr2xr2zttp5q572iuvbdftp4oekz53
==> Installing zlib-1.3.1-gu4egx466spvhmcxmqr5fpodishbjnta [11/91]
==> No binary for zlib-1.3.1-gu4egx466spvhmcxmqr5fpodishbjnta found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9a/9a93b2b7dfdac77ceba5a558a580e74667dd6fede4585b91eefb60f03b72df23.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-gu4egx466spvhmcxmqr5fpodishbjnta
  Stage: 0.91s.  Edit: 0.26s.  Build: 0.49s.  Install: 0.09s.  Post-install: 0.01s.  Total: 1.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zlib-1.3.1-gu4egx466spvhmcxmqr5fpodishbjnta
==> Installing libsigsegv-2.14-glv3bzwwk7uqrsl722pmirgftt7yx5n3 [12/91]
==> No binary for libsigsegv-2.14-glv3bzwwk7uqrsl722pmirgftt7yx5n3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-glv3bzwwk7uqrsl722pmirgftt7yx5n3
  Stage: 0.56s.  Autoreconf: 0.00s.  Configure: 2.60s.  Build: 0.47s.  Install: 0.09s.  Post-install: 0.01s.  Total: 3.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libsigsegv-2.14-glv3bzwwk7uqrsl722pmirgftt7yx5n3
==> Installing numdiff-5.9.0-i6xdajecbzlv76y5omufqabna7iyigec [13/91]
==> No binary for numdiff-5.9.0-i6xdajecbzlv76y5omufqabna7iyigec found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-i6xdajecbzlv76y5omufqabna7iyigec
  Stage: 0.87s.  Autoreconf: 0.00s.  Configure: 2.54s.  Build: 0.13s.  Install: 0.26s.  Post-install: 0.01s.  Total: 3.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/numdiff-5.9.0-i6xdajecbzlv76y5omufqabna7iyigec
==> Installing libffi-3.4.6-bo7bthqrrndidbucuzvycumg2q7n7dec [14/91]
==> No binary for libffi-3.4.6-bo7bthqrrndidbucuzvycumg2q7n7dec found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b0/b0dea9df23c863a7a50e825440f3ebffabd65df1497108e5d437747843895a4e.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-bo7bthqrrndidbucuzvycumg2q7n7dec
  Stage: 0.87s.  Autoreconf: 0.00s.  Configure: 2.61s.  Build: 1.02s.  Install: 0.16s.  Post-install: 0.01s.  Total: 4.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libffi-3.4.6-bo7bthqrrndidbucuzvycumg2q7n7dec
==> Installing libiconv-1.17-7rzijy6toonyhxm7dd2ssjxdf42p3j7k [15/91]
==> No binary for libiconv-1.17-7rzijy6toonyhxm7dd2ssjxdf42p3j7k found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-7rzijy6toonyhxm7dd2ssjxdf42p3j7k
  Stage: 1.62s.  Autoreconf: 0.00s.  Configure: 8.05s.  Build: 7.60s.  Install: 0.37s.  Post-install: 0.03s.  Total: 17.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libiconv-1.17-7rzijy6toonyhxm7dd2ssjxdf42p3j7k
==> Installing pcre2-10.44-hlnazxmicjldtvpdxz7x2ppqr6jbwwft [16/91]
==> No binary for pcre2-10.44-hlnazxmicjldtvpdxz7x2ppqr6jbwwft found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/d3/d34f02e113cf7193a1ebf2770d3ac527088d485d4e047ed10e5d217c6ef5de96.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.44-hlnazxmicjldtvpdxz7x2ppqr6jbwwft
  Stage: 1.14s.  Autoreconf: 0.00s.  Configure: 2.26s.  Build: 9.18s.  Install: 0.36s.  Post-install: 0.04s.  Total: 13.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/pcre2-10.44-hlnazxmicjldtvpdxz7x2ppqr6jbwwft
==> Installing pkgconf-2.3.0-s24xwefezat7aqeqylik5zy6vs5i7j6o [17/91]
==> No binary for pkgconf-2.3.0-s24xwefezat7aqeqylik5zy6vs5i7j6o found: installing from source
==> Fetching https://distfiles.ariadne.space/pkgconf/pkgconf-2.3.0.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.3.0-s24xwefezat7aqeqylik5zy6vs5i7j6o
  Stage: 1.20s.  Autoreconf: 0.00s.  Configure: 1.63s.  Build: 0.84s.  Install: 0.14s.  Post-install: 0.01s.  Total: 3.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/pkgconf-2.3.0-s24xwefezat7aqeqylik5zy6vs5i7j6o
==> Installing berkeley-db-18.1.40-7pbovocdr7hrspo7skd3pxtnbynwcxkz [18/91]
==> No binary for berkeley-db-18.1.40-7pbovocdr7hrspo7skd3pxtnbynwcxkz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-7pbovocdr7hrspo7skd3pxtnbynwcxkz
  Stage: 7.02s.  Autoreconf: 0.00s.  Configure: 7.97s.  Build: 5.72s.  Install: 0.24s.  Post-install: 0.02s.  Total: 21.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/berkeley-db-18.1.40-7pbovocdr7hrspo7skd3pxtnbynwcxkz
==> Installing util-macros-1.20.1-u3yvostbbtudbr3yr63dnk67zrxyqllv [19/91]
==> No binary for util-macros-1.20.1-u3yvostbbtudbr3yr63dnk67zrxyqllv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0b/0b308f62dce78ac0f4d9de6888234bf170f276b64ac7c96e99779bb4319bcef5.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-u3yvostbbtudbr3yr63dnk67zrxyqllv
  Stage: 0.39s.  Autoreconf: 0.00s.  Configure: 1.17s.  Build: 0.00s.  Install: 0.01s.  Post-install: 0.01s.  Total: 1.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/util-macros-1.20.1-u3yvostbbtudbr3yr63dnk67zrxyqllv
==> Installing zstd-1.5.6-fb3sht37kv5r2tuifptstknftr5tlpnq [20/91]
==> No binary for zstd-1.5.6-fb3sht37kv5r2tuifptstknftr5tlpnq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/30/30f35f71c1203369dc979ecde0400ffea93c27391bfd2ac5a9715d2173d92ff7.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-fb3sht37kv5r2tuifptstknftr5tlpnq
  Stage: 0.99s.  Edit: 0.00s.  Build: 0.00s.  Install: 15.16s.  Post-install: 0.01s.  Total: 16.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zstd-1.5.6-fb3sht37kv5r2tuifptstknftr5tlpnq
==> Installing pigz-2.8-3xrtixbqyfwgj7ugvlwbbxwujy2uwo6x [21/91]
==> No binary for pigz-2.8-3xrtixbqyfwgj7ugvlwbbxwujy2uwo6x found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2f/2f7f6a6986996d21cb8658535fff95f1c7107ddce22b5324f4b41890e2904706.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-3xrtixbqyfwgj7ugvlwbbxwujy2uwo6x
  Stage: 0.44s.  Edit: 0.00s.  Build: 1.29s.  Install: 0.00s.  Post-install: 0.01s.  Total: 1.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/pigz-2.8-3xrtixbqyfwgj7ugvlwbbxwujy2uwo6x
==> Installing libbsd-0.12.2-ju6gejee5coj42jova34g2vkpfb76mar [22/91]
==> No binary for libbsd-0.12.2-ju6gejee5coj42jova34g2vkpfb76mar found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b8/b88cc9163d0c652aaf39a99991d974ddba1c3a9711db8f1b5838af2a14731014.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-ju6gejee5coj42jova34g2vkpfb76mar
  Stage: 0.57s.  Autoreconf: 0.00s.  Configure: 3.87s.  Build: 1.07s.  Install: 0.19s.  Post-install: 0.04s.  Total: 5.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libbsd-0.12.2-ju6gejee5coj42jova34g2vkpfb76mar
==> Installing diffutils-3.10-ihujcy2keog4afn3oq2ksupo5zzjlzmw [23/91]
==> No binary for diffutils-3.10-ihujcy2keog4afn3oq2ksupo5zzjlzmw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/90/90e5e93cc724e4ebe12ede80df1634063c7a855692685919bfe60b556c9bd09e.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-ihujcy2keog4afn3oq2ksupo5zzjlzmw
  Stage: 0.97s.  Autoreconf: 0.00s.  Configure: 18.08s.  Build: 1.45s.  Install: 0.33s.  Post-install: 0.03s.  Total: 20.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/diffutils-3.10-ihujcy2keog4afn3oq2ksupo5zzjlzmw
==> Installing libxml2-2.13.5-yyfgcsinlrmu7r4665ayg4z74pu3lg7a [24/91]
==> No binary for libxml2-2.13.5-yyfgcsinlrmu7r4665ayg4z74pu3lg7a found: installing from source
==> Fetching https://download.gnome.org/sources/libxml2/2.13/libxml2-2.13.5.tar.xz
==> Fetching https://mirror.spack.io/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-yyfgcsinlrmu7r4665ayg4z74pu3lg7a/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.13.5-yyfgcsinlrmu7r4665ayg4z74pu3lg7a/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.13.5-yyfgcsinlrmu7r4665ayg4z74pu3lg7a
  Stage: 2.68s.  Autoreconf: 0.00s.  Configure: 2.29s.  Build: 5.55s.  Install: 0.18s.  Post-install: 0.03s.  Total: 10.76s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libxml2-2.13.5-yyfgcsinlrmu7r4665ayg4z74pu3lg7a
==> Installing swig-4.1.1-fihf4t2zow4zfzhy6iusy4tbcsh5uzzx [25/91]
==> No binary for swig-4.1.1-fihf4t2zow4zfzhy6iusy4tbcsh5uzzx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-fihf4t2zow4zfzhy6iusy4tbcsh5uzzx
  Stage: 2.34s.  Autoreconf: 0.00s.  Configure: 3.80s.  Build: 3.65s.  Install: 1.81s.  Post-install: 0.11s.  Total: 11.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/swig-4.1.1-fihf4t2zow4zfzhy6iusy4tbcsh5uzzx
==> Installing util-linux-uuid-2.40.2-jfh2rwirpmqjnjai37r2evn2seoggw2l [26/91]
==> No binary for util-linux-uuid-2.40.2-jfh2rwirpmqjnjai37r2evn2seoggw2l found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/7b/7bec316b713a14c6be1a5721aa0e56a3b6170277329e6e1f1a56013cc91eece0.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.2-jfh2rwirpmqjnjai37r2evn2seoggw2l
  Stage: 4.67s.  Autoreconf: 0.00s.  Configure: 10.06s.  Build: 0.58s.  Install: 0.27s.  Post-install: 0.03s.  Total: 15.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/util-linux-uuid-2.40.2-jfh2rwirpmqjnjai37r2evn2seoggw2l
==> Installing ncurses-6.5-mg2kbczfyfda3v7vmfdvnrdjarhvetyy [27/91]
==> No binary for ncurses-6.5-mg2kbczfyfda3v7vmfdvnrdjarhvetyy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/13/136d91bc269a9a5785e5f9e980bc76ab57428f604ce3e5a5a90cebc767971cc6.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-mg2kbczfyfda3v7vmfdvnrdjarhvetyy
  Stage: 1.27s.  Autoreconf: 0.00s.  Configure: 19.84s.  Build: 14.20s.  Install: 3.70s.  Post-install: 0.36s.  Total: 39.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/ncurses-6.5-mg2kbczfyfda3v7vmfdvnrdjarhvetyy
==> Installing libpciaccess-0.17-btyi4crtcm6pi2mrqbxg45zrlrnwnm6h [28/91]
==> No binary for libpciaccess-0.17-btyi4crtcm6pi2mrqbxg45zrlrnwnm6h found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-btyi4crtcm6pi2mrqbxg45zrlrnwnm6h
  Stage: 0.59s.  Autoreconf: 0.00s.  Configure: 2.58s.  Build: 0.70s.  Install: 0.11s.  Post-install: 0.01s.  Total: 4.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libpciaccess-0.17-btyi4crtcm6pi2mrqbxg45zrlrnwnm6h
==> Installing expat-2.6.4-jvwyfrtjodergxnvkkowdemlok2scu7x [29/91]
==> No binary for expat-2.6.4-jvwyfrtjodergxnvkkowdemlok2scu7x found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8d/8dc480b796163d4436e6f1352e71800a774f73dbae213f1860b60607d2a83ada.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.4-jvwyfrtjodergxnvkkowdemlok2scu7x
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 2.85s.  Build: 3.62s.  Install: 0.17s.  Post-install: 0.01s.  Total: 7.35s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/expat-2.6.4-jvwyfrtjodergxnvkkowdemlok2scu7x
==> Installing m4-1.4.19-nse6neojttigqspnpzl2jdtthucqhkai [30/91]
==> No binary for m4-1.4.19-nse6neojttigqspnpzl2jdtthucqhkai found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-nse6neojttigqspnpzl2jdtthucqhkai
  Stage: 1.19s.  Autoreconf: 0.00s.  Configure: 21.71s.  Build: 3.23s.  Install: 0.38s.  Post-install: 0.02s.  Total: 26.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/m4-1.4.19-nse6neojttigqspnpzl2jdtthucqhkai
==> Installing bzip2-1.0.8-5idlvj4kpylapwu732pa3bqlw547jbzl [31/91]
==> No binary for bzip2-1.0.8-5idlvj4kpylapwu732pa3bqlw547jbzl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-5idlvj4kpylapwu732pa3bqlw547jbzl
  Stage: 0.63s.  Install: 1.76s.  Post-install: 0.01s.  Total: 2.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/bzip2-1.0.8-5idlvj4kpylapwu732pa3bqlw547jbzl
==> Installing nghttp2-1.64.0-uuvpxfnbzidtnnevi3lgow5rfxkq4wh2 [32/91]
==> No binary for nghttp2-1.64.0-uuvpxfnbzidtnnevi3lgow5rfxkq4wh2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/20/20e73f3cf9db3f05988996ac8b3a99ed529f4565ca91a49eb0550498e10621e8.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.64.0-uuvpxfnbzidtnnevi3lgow5rfxkq4wh2
  Stage: 1.07s.  Autoreconf: 0.00s.  Configure: 5.98s.  Build: 2.63s.  Install: 0.18s.  Post-install: 0.01s.  Total: 9.90s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/nghttp2-1.64.0-uuvpxfnbzidtnnevi3lgow5rfxkq4wh2
==> Installing libedit-3.1-20240808-sfjqjchp7o7laycp7d5g5g6wnsrummly [33/91]
==> No binary for libedit-3.1-20240808-sfjqjchp7o7laycp7d5g5g6wnsrummly found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/5f/5f0573349d77c4a48967191cdd6634dd7aa5f6398c6a57fe037cc02696d6099f.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20240808-sfjqjchp7o7laycp7d5g5g6wnsrummly
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 3.18s.  Build: 1.72s.  Install: 0.14s.  Post-install: 0.01s.  Total: 5.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libedit-3.1-20240808-sfjqjchp7o7laycp7d5g5g6wnsrummly
==> Installing readline-8.2-5mcoi2uk6tn2zksto6cy7tmup4t67jmn [34/91]
==> No binary for readline-8.2-5mcoi2uk6tn2zksto6cy7tmup4t67jmn found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3feb7171f16a84ee82ca18a36d7b9be109a52c04f492a053331d7d1095007c35.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/bb/bbf97f1ec40a929edab5aa81998c1e2ef435436c597754916e6a5868f273aff7
==> Fetching https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-002
==> Fetching https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-003
==> Fetching https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-004
==> Fetching https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-005
==> Fetching https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-006
==> Fetching https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-007
==> Fetching https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-008
==> Fetching https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-009
==> Fetching https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-010
==> Fetching https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-011
==> Fetching https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-012
==> Fetching https://ftpmirror.gnu.org/readline/readline-8.2-patches/readline82-013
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
==> readline: Successfully installed readline-8.2-5mcoi2uk6tn2zksto6cy7tmup4t67jmn
  Stage: 25.31s.  Autoreconf: 0.00s.  Configure: 3.47s.  Build: 1.19s.  Install: 0.09s.  Post-install: 0.02s.  Total: 30.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/readline-8.2-5mcoi2uk6tn2zksto6cy7tmup4t67jmn
==> Installing hwloc-2.11.1-c24vg2omsracl4e4cl2dy7fzlkniwue3 [35/91]
==> No binary for hwloc-2.11.1-c24vg2omsracl4e4cl2dy7fzlkniwue3 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9f/9f320925cfd0daeaf3a3d724c93e127ecac63750c623654dca0298504aac4c2c.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.11.1-c24vg2omsracl4e4cl2dy7fzlkniwue3
  Stage: 1.84s.  Autoreconf: 0.00s.  Configure: 7.31s.  Build: 5.88s.  Install: 0.44s.  Post-install: 0.08s.  Total: 15.64s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/hwloc-2.11.1-c24vg2omsracl4e4cl2dy7fzlkniwue3
==> Installing bison-3.8.2-4yd4umvhgo7zduszj2amgdquzu6mkwd5 [36/91]
==> No binary for bison-3.8.2-4yd4umvhgo7zduszj2amgdquzu6mkwd5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-4yd4umvhgo7zduszj2amgdquzu6mkwd5
  Stage: 1.78s.  Autoreconf: 0.00s.  Configure: 17.19s.  Build: 1.63s.  Install: 0.61s.  Post-install: 0.10s.  Total: 21.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/bison-3.8.2-4yd4umvhgo7zduszj2amgdquzu6mkwd5
==> Installing tar-1.35-nx3eevr2t33tbidklslapnop6veochgl [37/91]
==> No binary for tar-1.35-nx3eevr2t33tbidklslapnop6veochgl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/14/14d55e32063ea9526e057fbf35fcabd53378e769787eff7919c3755b02d2b57e.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.35-nx3eevr2t33tbidklslapnop6veochgl
  Stage: 1.54s.  Autoreconf: 0.00s.  Configure: 21.23s.  Build: 2.30s.  Install: 0.29s.  Post-install: 0.01s.  Total: 25.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/tar-1.35-nx3eevr2t33tbidklslapnop6veochgl
==> Installing gdbm-1.23-knnhhsadyf63hhfxw6pthjifjesua4iq [38/91]
==> No binary for gdbm-1.23-knnhhsadyf63hhfxw6pthjifjesua4iq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-knnhhsadyf63hhfxw6pthjifjesua4iq
  Stage: 5.78s.  Autoreconf: 0.00s.  Configure: 2.73s.  Build: 1.65s.  Install: 0.37s.  Post-install: 0.02s.  Total: 10.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gdbm-1.23-knnhhsadyf63hhfxw6pthjifjesua4iq
==> Installing sqlite-3.46.0-tuem2jipaqutmexutdwamaxsmuxqo6ss [39/91]
==> No binary for sqlite-3.46.0-tuem2jipaqutmexutdwamaxsmuxqo6ss found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/6f/6f8e6a7b335273748816f9b3b62bbdc372a889de8782d7f048c653a447417a7d.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.46.0-tuem2jipaqutmexutdwamaxsmuxqo6ss
  Stage: 1.23s.  Autoreconf: 0.00s.  Configure: 2.04s.  Build: 1m 6.14s.  Install: 0.14s.  Post-install: 0.04s.  Total: 1m 9.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/sqlite-3.46.0-tuem2jipaqutmexutdwamaxsmuxqo6ss
==> Installing gettext-0.23.1-gv7nymlphp6rgzkeez7uilo2jzzoquqp [40/91]
==> No binary for gettext-0.23.1-gv7nymlphp6rgzkeez7uilo2jzzoquqp found: installing from source
==> Fetching https://ftpmirror.gnu.org/gettext/gettext-0.23.1.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.23.1-gv7nymlphp6rgzkeez7uilo2jzzoquqp
  Stage: 19.37s.  Autoreconf: 0.00s.  Configure: 1m 19.51s.  Build: 1m 15.45s.  Install: 7.64s.  Post-install: 0.30s.  Total: 3m 2.34s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gettext-0.23.1-gv7nymlphp6rgzkeez7uilo2jzzoquqp
==> Installing perl-5.40.0-tr7tumx5d3u4lxo2lbmxi32u3twfr3af [41/91]
==> No binary for perl-5.40.0-tr7tumx5d3u4lxo2lbmxi32u3twfr3af found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c7/c740348f357396327a9795d3e8323bafd0fe8a5c7835fc1cbaba0cc8dfe7161f.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-tr7tumx5d3u4lxo2lbmxi32u3twfr3af/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.40.0-tr7tumx5d3u4lxo2lbmxi32u3twfr3af/spack-src/cpanm/cpanm
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.40.0-tr7tumx5d3u4lxo2lbmxi32u3twfr3af
  Stage: 5.73s.  Configure: 34.01s.  Build: 25.92s.  Install: 15.35s.  Post-install: 0.43s.  Total: 1m 21.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/perl-5.40.0-tr7tumx5d3u4lxo2lbmxi32u3twfr3af
==> Installing findutils-4.10.0-qauki7jggsidj7uylvyttdhmb3ao66sl [42/91]
==> No binary for findutils-4.10.0-qauki7jggsidj7uylvyttdhmb3ao66sl found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/13/1387e0b67ff247d2abde998f90dfbf70c1491391a59ddfecb8ae698789f0a4f5.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.10.0-qauki7jggsidj7uylvyttdhmb3ao66sl
  Stage: 1.06s.  Autoreconf: 0.00s.  Configure: 25.92s.  Build: 2.77s.  Install: 0.78s.  Post-install: 0.03s.  Total: 30.61s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/findutils-4.10.0-qauki7jggsidj7uylvyttdhmb3ao66sl
==> Installing libxcrypt-4.4.35-msltbg4z5xywk2y7pdqckxtf6td56msc [43/91]
==> No binary for libxcrypt-4.4.35-msltbg4z5xywk2y7pdqckxtf6td56msc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-msltbg4z5xywk2y7pdqckxtf6td56msc
  Stage: 0.62s.  Autoreconf: 0.00s.  Configure: 3.06s.  Build: 1.63s.  Install: 0.13s.  Post-install: 0.02s.  Total: 5.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libxcrypt-4.4.35-msltbg4z5xywk2y7pdqckxtf6td56msc
==> Installing autoconf-2.72-xpmb54uw2dx7nfxsjm6nsna4jznkc7ru [44/91]
==> No binary for autoconf-2.72-xpmb54uw2dx7nfxsjm6nsna4jznkc7ru found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/af/afb181a76e1ee72832f6581c0eddf8df032b83e2e0239ef79ebedc4467d92d6e.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-xpmb54uw2dx7nfxsjm6nsna4jznkc7ru
  Stage: 0.94s.  Autoreconf: 0.00s.  Configure: 1.17s.  Build: 0.13s.  Install: 0.06s.  Post-install: 0.02s.  Total: 2.38s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/autoconf-2.72-xpmb54uw2dx7nfxsjm6nsna4jznkc7ru
==> Installing openssl-3.4.0-t47xljpwajqcvzzsjyoneizic7k32uag [45/91]
==> No binary for openssl-3.4.0-t47xljpwajqcvzzsjyoneizic7k32uag found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/e1/e15dda82fe2fe8139dc2ac21a36d4ca01d5313c75f99f46c4e8a27709b7294bf.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.4.0-t47xljpwajqcvzzsjyoneizic7k32uag
  Stage: 4.47s.  Install: 33.98s.  Post-install: 0.05s.  Total: 38.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openssl-3.4.0-t47xljpwajqcvzzsjyoneizic7k32uag
==> Installing libtool-2.4.7-psns2gbon4fedivlxyclpvss2bjlpghd [46/91]
==> No binary for libtool-2.4.7-psns2gbon4fedivlxyclpvss2bjlpghd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-psns2gbon4fedivlxyclpvss2bjlpghd
  Stage: 0.96s.  Autoreconf: 0.00s.  Configure: 3.56s.  Build: 0.99s.  Install: 0.22s.  Post-install: 0.02s.  Total: 5.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libtool-2.4.7-psns2gbon4fedivlxyclpvss2bjlpghd
==> Installing automake-1.16.5-j2spmc3hwobta4p3kfwtcws6szg6d6jo [47/91]
==> No binary for automake-1.16.5-j2spmc3hwobta4p3kfwtcws6szg6d6jo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-j2spmc3hwobta4p3kfwtcws6szg6d6jo
  Stage: 1.01s.  Autoreconf: 0.00s.  Configure: 1.23s.  Build: 0.22s.  Install: 0.09s.  Post-install: 0.03s.  Total: 2.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/automake-1.16.5-j2spmc3hwobta4p3kfwtcws6szg6d6jo
==> Installing curl-8.11.1-hxacouevflzxuavdjeeccs5atdfpty4s [48/91]
==> No binary for curl-8.11.1-hxacouevflzxuavdjeeccs5atdfpty4s found: installing from source
==> Fetching https://curl.haxx.se/download/curl-8.11.1.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.11.1-hxacouevflzxuavdjeeccs5atdfpty4s
  Stage: 8.98s.  Autoreconf: 0.00s.  Configure: 11.15s.  Build: 5.28s.  Install: 0.36s.  Post-install: 0.02s.  Total: 25.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/curl-8.11.1-hxacouevflzxuavdjeeccs5atdfpty4s
==> Installing python-3.11.7-5s3ryvm47tsurypxgjynkoqavgdjal2b [49/91]
==> No binary for python-3.11.7-5s3ryvm47tsurypxgjynkoqavgdjal2b found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/06/068c05f82262e57641bd93458dfa883128858f5f4997aad7a36fd25b13b29209.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-5s3ryvm47tsurypxgjynkoqavgdjal2b
  Stage: 6.16s.  Configure: 20.05s.  Build: 19.57s.  Install: 4.57s.  Post-install: 1.19s.  Total: 51.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/python-3.11.7-5s3ryvm47tsurypxgjynkoqavgdjal2b
==> Installing krb5-1.21.3-yuck6pqzgrlosgpjleua2bj2zx5cau3e [50/91]
==> No binary for krb5-1.21.3-yuck6pqzgrlosgpjleua2bj2zx5cau3e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b7/b7a4cd5ead67fb08b980b21abd150ff7217e85ea320c9ed0c6dadd304840ad35.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.3-yuck6pqzgrlosgpjleua2bj2zx5cau3e
  Stage: 2.44s.  Autoreconf: 0.00s.  Configure: 8.19s.  Build: 10.73s.  Install: 0.60s.  Post-install: 0.05s.  Total: 22.07s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/krb5-1.21.3-yuck6pqzgrlosgpjleua2bj2zx5cau3e
==> Installing libevent-2.1.12-q56y2pqnbltgi67y6t6gtmimmpna7mlq [51/91]
==> No binary for libevent-2.1.12-q56y2pqnbltgi67y6t6gtmimmpna7mlq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-q56y2pqnbltgi67y6t6gtmimmpna7mlq
  Stage: 0.72s.  Autoreconf: 0.00s.  Configure: 6.41s.  Build: 3.25s.  Install: 0.32s.  Post-install: 0.03s.  Total: 10.77s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libevent-2.1.12-q56y2pqnbltgi67y6t6gtmimmpna7mlq
==> Installing numactl-2.0.18-ozczmnzuw43dwaoxdaltutkq2x7wmq6y [52/91]
==> No binary for numactl-2.0.18-ozczmnzuw43dwaoxdaltutkq2x7wmq6y found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8c/8cd6c13f3096e9c2293c1d732f56e2aa37a7ada1a98deed3fac7bd6da1aaaaf6.tar.gz
==> No patches needed for numactl
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.18-ozczmnzuw43dwaoxdaltutkq2x7wmq6y
  Stage: 0.49s.  Autoreconf: 3.18s.  Configure: 1.47s.  Build: 1.29s.  Install: 0.18s.  Post-install: 0.02s.  Total: 6.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/numactl-2.0.18-ozczmnzuw43dwaoxdaltutkq2x7wmq6y
==> Installing cmake-3.31.2-u375bfb4d3q3o4nqo34ka5rv7mh6rztd [53/91]
==> No binary for cmake-3.31.2-u375bfb4d3q3o4nqo34ka5rv7mh6rztd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/42/42abb3f48f37dbd739cdfeb19d3712db0c5935ed5c2aef6c340f9ae9114238a2.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.31.2-u375bfb4d3q3o4nqo34ka5rv7mh6rztd
  Stage: 3.18s.  Bootstrap: 42.33s.  Build: 1m 52.61s.  Install: 2.22s.  Post-install: 1.89s.  Total: 2m 42.28s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/cmake-3.31.2-u375bfb4d3q3o4nqo34ka5rv7mh6rztd
==> Installing python-venv-1.0-ibwnr4mf55qzimrf7yvtxc42dhiq4eyh [54/91]
==> No binary for python-venv-1.0-ibwnr4mf55qzimrf7yvtxc42dhiq4eyh found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-ibwnr4mf55qzimrf7yvtxc42dhiq4eyh
  Stage: 0.00s.  Install: 0.03s.  Post-install: 0.02s.  Total: 0.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/python-venv-1.0-ibwnr4mf55qzimrf7yvtxc42dhiq4eyh
==> Installing esp-121Lin-3ano4g7i2dzuiaj4czfh3u3qx2pv2lj2 [55/91]
==> No binary for esp-121Lin-3ano4g7i2dzuiaj4czfh3u3qx2pv2lj2 found: installing from source
==> Fetching https://acdl.mit.edu/ESP/archive/ESP121Lin.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-3ano4g7i2dzuiaj4czfh3u3qx2pv2lj2
  Stage: 1m 20.95s.  Install: 0.33s.  Post-install: 0.85s.  Total: 1m 22.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/esp-121Lin-3ano4g7i2dzuiaj4czfh3u3qx2pv2lj2
==> Installing re2c-3.1-5p7qnvkxlmu6qlzwq32skri3z5flky3x [56/91]
==> No binary for re2c-3.1-5p7qnvkxlmu6qlzwq32skri3z5flky3x found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0ac299ad359e3f512b06a99397d025cfff81d3be34464ded0656f8a96676c029.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'autoreconf'
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-3.1-5p7qnvkxlmu6qlzwq32skri3z5flky3x
  Stage: 0.90s.  Autoreconf: 0.00s.  Configure: 2.36s.  Build: 15.07s.  Install: 0.21s.  Post-install: 0.10s.  Total: 18.71s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/re2c-3.1-5p7qnvkxlmu6qlzwq32skri3z5flky3x
==> Installing openssh-9.9p1-jvlfflppkeo23rs6ybidr2b3fvwymhk4 [57/91]
==> No binary for openssh-9.9p1-jvlfflppkeo23rs6ybidr2b3fvwymhk4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/b3/b343fbcdbff87f15b1986e6e15d6d4fc9a7d36066be6b7fb507087ba8f966c02.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.9p1-jvlfflppkeo23rs6ybidr2b3fvwymhk4
  Stage: 0.95s.  Autoreconf: 0.00s.  Configure: 21.59s.  Build: 3.29s.  Install: 0.38s.  Post-install: 0.03s.  Total: 26.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openssh-9.9p1-jvlfflppkeo23rs6ybidr2b3fvwymhk4
==> Installing pmix-5.0.5-wbfbafrsuzekhya5kriadckv7vfsj3r2 [58/91]
==> No binary for pmix-5.0.5-wbfbafrsuzekhya5kriadckv7vfsj3r2 found: installing from source
==> Fetching https://github.com/openpmix/openpmix/releases/download/v5.0.5/pmix-5.0.5.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.5-wbfbafrsuzekhya5kriadckv7vfsj3r2
  Stage: 4.27s.  Autoreconf: 0.00s.  Configure: 12.34s.  Build: 42.27s.  Install: 1.81s.  Post-install: 0.09s.  Total: 1m 0.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/pmix-5.0.5-wbfbafrsuzekhya5kriadckv7vfsj3r2
==> Installing snappy-1.2.1-ohgthxufuxz6imgxysorqcnnrfgztc7e [59/91]
==> No binary for snappy-1.2.1-ohgthxufuxz6imgxysorqcnnrfgztc7e found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/73/736aeb64d86566d2236ddffa2865ee5d7a82d26c9016b36218fcc27ea4f09f86.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.2.1-ohgthxufuxz6imgxysorqcnnrfgztc7e
  Stage: 0.73s.  Cmake: 1.79s.  Build: 1.38s.  Install: 0.02s.  Post-install: 0.01s.  Total: 3.98s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/snappy-1.2.1-ohgthxufuxz6imgxysorqcnnrfgztc7e
==> Installing netlib-lapack-3.12.0-cwc6yfhgiulhyjgiqnegrdjk6aywfprw [60/91]
==> No binary for netlib-lapack-3.12.0-cwc6yfhgiulhyjgiqnegrdjk6aywfprw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ea/eac9570f8e0ad6f30ce4b963f4f033f0f643e7c3912fc9ee6cd99120675ad48b.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.12.0-cwc6yfhgiulhyjgiqnegrdjk6aywfprw
  Stage: 2.46s.  Cmake: 2.58s.  Build: 35.19s.  Install: 0.70s.  Post-install: 0.05s.  Total: 41.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/netlib-lapack-3.12.0-cwc6yfhgiulhyjgiqnegrdjk6aywfprw
==> Installing metis-5.1.0-p4c4srcqugzwppkdlazyv7u6xsh6gbdd [61/91]
==> No binary for metis-5.1.0-p4c4srcqugzwppkdlazyv7u6xsh6gbdd found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-p4c4srcqugzwppkdlazyv7u6xsh6gbdd
  Stage: 1.80s.  Cmake: 0.38s.  Build: 1.63s.  Install: 0.07s.  Post-install: 0.02s.  Total: 3.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/metis-5.1.0-p4c4srcqugzwppkdlazyv7u6xsh6gbdd
==> Installing jsoncpp-1.9.6-36gjw6thg32qa7a3byfqmzkcbp7qmy4x [62/91]
==> No binary for jsoncpp-1.9.6-36gjw6thg32qa7a3byfqmzkcbp7qmy4x found: installing from source
==> Fetching https://github.com/open-source-parsers/jsoncpp/archive/1.9.6.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.6-36gjw6thg32qa7a3byfqmzkcbp7qmy4x
  Stage: 1.58s.  Cmake: 0.55s.  Build: 2.58s.  Install: 0.04s.  Post-install: 0.03s.  Total: 4.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/jsoncpp-1.9.6-36gjw6thg32qa7a3byfqmzkcbp7qmy4x
==> Installing arborx-v1.1-ufxdw7obuxbb6d3v7kfpr62fjmnzhvpw [63/91]
==> No binary for arborx-v1.1-ufxdw7obuxbb6d3v7kfpr62fjmnzhvpw found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-ufxdw7obuxbb6d3v7kfpr62fjmnzhvpw
  Stage: 0.68s.  Cmake: 0.14s.  Build: 0.02s.  Install: 0.02s.  Post-install: 0.02s.  Total: 0.92s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/arborx-v1.1-ufxdw7obuxbb6d3v7kfpr62fjmnzhvpw
==> Installing googletest-1.15.2-f7rzo7g7ycz4k5run5qrhiwsyfvxxjjr [64/91]
==> No binary for googletest-1.15.2-f7rzo7g7ycz4k5run5qrhiwsyfvxxjjr found: installing from source
==> Fetching https://github.com/google/googletest/archive/refs/tags/v1.15.2.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.15.2-f7rzo7g7ycz4k5run5qrhiwsyfvxxjjr
  Stage: 2.24s.  Cmake: 0.29s.  Build: 12.14s.  Install: 0.05s.  Post-install: 0.03s.  Total: 14.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/googletest-1.15.2-f7rzo7g7ycz4k5run5qrhiwsyfvxxjjr
==> Installing libaec-1.0.6-zenceskfcz3jdfutrp23ilrg3hnphpvz [65/91]
==> No binary for libaec-1.0.6-zenceskfcz3jdfutrp23ilrg3hnphpvz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-zenceskfcz3jdfutrp23ilrg3hnphpvz
  Stage: 1.29s.  Cmake: 0.28s.  Build: 0.64s.  Install: 0.04s.  Post-install: 0.02s.  Total: 2.32s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/libaec-1.0.6-zenceskfcz3jdfutrp23ilrg3hnphpvz
==> Installing py-pip-24.3.1-4ysjyzy6qtqxolvox3c5fdwpimtbkjsb [66/91]
==> No binary for py-pip-24.3.1-4ysjyzy6qtqxolvox3c5fdwpimtbkjsb found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/37/3790624780082365f47549d032f3770eeb2b1e8bd1f7b2e02dace1afa361b4ed.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-24.3.1-4ysjyzy6qtqxolvox3c5fdwpimtbkjsb
  Stage: 0.99s.  Install: 1.64s.  Post-install: 0.13s.  Total: 2.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-pip-24.3.1-4ysjyzy6qtqxolvox3c5fdwpimtbkjsb
==> Installing ninja-1.12.1-qrawoy5crdnqfxk5am6f4hvbfne2fm3c [67/91]
==> No binary for ninja-1.12.1-qrawoy5crdnqfxk5am6f4hvbfne2fm3c found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/82/821bdff48a3f683bc4bb3b6f0b5fe7b2d647cf65d52aeb63328c91a6c6df285a.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> Fetching https://github.com/ninja-build/ninja/commit/f14a949534d673f847c407644441c8f37e130ce9.patch?full_index=1
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-googletest-qrawoy5crdnqfxk5am6f4hvbfne2fm3c/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-ninja-1.12.1-qrawoy5crdnqfxk5am6f4hvbfne2fm3c/spack-src/gtest
==> Applied patch https://github.com/ninja-build/ninja/commit/f14a949534d673f847c407644441c8f37e130ce9.patch?full_index=1
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.1-qrawoy5crdnqfxk5am6f4hvbfne2fm3c
  Stage: 2.00s.  Configure: 17.86s.  Install: 0.01s.  Post-install: 0.03s.  Total: 19.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/ninja-1.12.1-qrawoy5crdnqfxk5am6f4hvbfne2fm3c
==> Installing openmpi-5.0.6-s6xacc7lbx6anwempd4mtjztoqn7brev [68/91]
==> No binary for openmpi-5.0.6-s6xacc7lbx6anwempd4mtjztoqn7brev found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bd/bd4183fcbc43477c254799b429df1a6e576c042e74a2d2f8b37d537b2ff98157.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.6-s6xacc7lbx6anwempd4mtjztoqn7brev
  Stage: 10.51s.  Autoreconf: 0.00s.  Configure: 52.08s.  Build: 1m 38.84s.  Install: 9.54s.  Post-install: 0.41s.  Total: 2m 51.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openmpi-5.0.6-s6xacc7lbx6anwempd4mtjztoqn7brev
==> Installing c-blosc-1.21.5-sxklcr2ytbiimv66e4zf65je3jhawokh [69/91]
==> No binary for c-blosc-1.21.5-sxklcr2ytbiimv66e4zf65je3jhawokh found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-sxklcr2ytbiimv66e4zf65je3jhawokh
  Stage: 1.04s.  Cmake: 0.23s.  Build: 0.85s.  Install: 0.04s.  Post-install: 0.02s.  Total: 2.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/c-blosc-1.21.5-sxklcr2ytbiimv66e4zf65je3jhawokh
==> Installing Tpmumps-3.0.4-dyi6heiyaqgckfpvglfbw26vlq5i2plm [70/91]
==> No binary for Tpmumps-3.0.4-dyi6heiyaqgckfpvglfbw26vlq5i2plm found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-dyi6heiyaqgckfpvglfbw26vlq5i2plm
  Stage: 1.45s.  Autoreconf: 1.56s.  Configure: 2.27s.  Build: 12.51s.  Install: 0.08s.  Post-install: 0.02s.  Total: 17.95s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/Tpmumps-3.0.4-dyi6heiyaqgckfpvglfbw26vlq5i2plm
==> Installing py-setuptools-69.2.0-skzqc7eww7r4onawldumjpmivqzpyrqm [71/91]
==> No binary for py-setuptools-69.2.0-skzqc7eww7r4onawldumjpmivqzpyrqm found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c2/c21c49fb1042386df081cb5d86759792ab89efca84cf114889191cd09aacc80c.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-69.2.0-skzqc7eww7r4onawldumjpmivqzpyrqm
  Stage: 0.62s.  Install: 0.64s.  Post-install: 0.08s.  Total: 1.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-setuptools-69.2.0-skzqc7eww7r4onawldumjpmivqzpyrqm
==> Installing py-wheel-0.41.2-tugoohkdr4oysvf2uglvfar7wkgh2btx [72/91]
==> No binary for py-wheel-0.41.2-tugoohkdr4oysvf2uglvfar7wkgh2btx found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-tugoohkdr4oysvf2uglvfar7wkgh2btx
  Stage: 0.38s.  Install: 0.33s.  Post-install: 0.03s.  Total: 0.79s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-wheel-0.41.2-tugoohkdr4oysvf2uglvfar7wkgh2btx
==> Installing hdf5-1.12.2-umowyp6upxciu3of2uku466nhmifmdkv [73/91]
==> No binary for hdf5-1.12.2-umowyp6upxciu3of2uku466nhmifmdkv found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/hdf5/find_package_zlib.patch
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-umowyp6upxciu3of2uku466nhmifmdkv
  Stage: 3.55s.  Cmake: 9.54s.  Build: 26.48s.  Install: 0.51s.  Post-install: 0.37s.  Total: 40.55s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/hdf5-1.12.2-umowyp6upxciu3of2uku466nhmifmdkv
==> Installing parmetis-4.0.3-okfaqfoxn3ndcfxnmfk3pmffrrxlilgy [74/91]
==> No binary for parmetis-4.0.3-okfaqfoxn3ndcfxnmfk3pmffrrxlilgy found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-okfaqfoxn3ndcfxnmfk3pmffrrxlilgy
  Stage: 1.66s.  Cmake: 0.30s.  Build: 1.30s.  Install: 0.06s.  Post-install: 0.03s.  Total: 3.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/parmetis-4.0.3-okfaqfoxn3ndcfxnmfk3pmffrrxlilgy
==> Installing parallel-netcdf-1.14.0-j7dxq4hxjay34o3raem6r6erdoo546t5 [75/91]
==> No binary for parallel-netcdf-1.14.0-j7dxq4hxjay34o3raem6r6erdoo546t5 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/57/575f189fb01c53f93b3d6ae0e506f46e19694807c81af0b9548e947995acf704.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.14.0-j7dxq4hxjay34o3raem6r6erdoo546t5
  Stage: 1.22s.  Autoreconf: 0.00s.  Configure: 10.38s.  Build: 33.17s.  Install: 0.50s.  Post-install: 0.05s.  Total: 45.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/parallel-netcdf-1.14.0-j7dxq4hxjay34o3raem6r6erdoo546t5
==> Installing ipopt-3.14.5-yqa3t7nymh2ylibygcz3hm55ork6hrvj [76/91]
==> No binary for ipopt-3.14.5-yqa3t7nymh2ylibygcz3hm55ork6hrvj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-yqa3t7nymh2ylibygcz3hm55ork6hrvj
  Stage: 1.05s.  Autoreconf: 0.00s.  Configure: 4.33s.  Build: 1m 33.02s.  Install: 0.46s.  Post-install: 0.03s.  Total: 1m 38.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/ipopt-3.14.5-yqa3t7nymh2ylibygcz3hm55ork6hrvj
==> Installing meson-1.5.1-xrnzdqi7swi4s5ytgk6qb5i2xtlifz2r [77/91]
==> No binary for meson-1.5.1-xrnzdqi7swi4s5ytgk6qb5i2xtlifz2r found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/55/55f6acd5bf72c14d4aa5a781993633f84a1d117bdf2c2057735902ced9b81390.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.5.1-xrnzdqi7swi4s5ytgk6qb5i2xtlifz2r
  Stage: 1.52s.  Install: 1.38s.  Post-install: 0.08s.  Total: 3.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/meson-1.5.1-xrnzdqi7swi4s5ytgk6qb5i2xtlifz2r
==> Installing py-cython-3.0.11-cfuk3nczovhzev62t44uzmdez32bziqo [78/91]
==> No binary for py-cython-3.0.11-cfuk3nczovhzev62t44uzmdez32bziqo found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/71/7146dd2af8682b4ca61331851e6aebce9fe5158e75300343f80c07ca80b1faff.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.11-cfuk3nczovhzev62t44uzmdez32bziqo
  Stage: 1.24s.  Install: 2m 46.82s.  Post-install: 0.12s.  Total: 2m 48.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-cython-3.0.11-cfuk3nczovhzev62t44uzmdez32bziqo
==> Installing py-flit-core-3.9.0-z6flz22zkthx6kkskdbcbnhdty5kmjrz [79/91]
==> No binary for py-flit-core-3.9.0-z6flz22zkthx6kkskdbcbnhdty5kmjrz found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-z6flz22zkthx6kkskdbcbnhdty5kmjrz
  Stage: 0.41s.  Install: 0.48s.  Post-install: 0.04s.  Total: 0.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-flit-core-3.9.0-z6flz22zkthx6kkskdbcbnhdty5kmjrz
==> Installing matio-1.5.26-ie45eza6yhymvcg2syf2n7w2ycooumyg [80/91]
==> No binary for matio-1.5.26-ie45eza6yhymvcg2syf2n7w2ycooumyg found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-ie45eza6yhymvcg2syf2n7w2ycooumyg
  Stage: 2.60s.  Autoreconf: 0.00s.  Configure: 3.67s.  Build: 17.02s.  Install: 0.12s.  Post-install: 0.04s.  Total: 23.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/matio-1.5.26-ie45eza6yhymvcg2syf2n7w2ycooumyg
==> Installing cgns-4.4.0-2d4wdpzpnwazpb2romu3fhtsyyfbvcpj [81/91]
==> No binary for cgns-4.4.0-2d4wdpzpnwazpb2romu3fhtsyyfbvcpj found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-2d4wdpzpnwazpb2romu3fhtsyyfbvcpj
  Stage: 0.90s.  Cmake: 0.88s.  Build: 26.58s.  Install: 0.09s.  Post-install: 0.04s.  Total: 28.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/cgns-4.4.0-2d4wdpzpnwazpb2romu3fhtsyyfbvcpj
==> Installing netcdf-c-4.9.2-zjcd6rbtdnnveof3xnqutugt5c77tlgc [82/91]
==> No binary for netcdf-c-4.9.2-zjcd6rbtdnnveof3xnqutugt5c77tlgc found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Fetching https://mirror.spack.io/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-zjcd6rbtdnnveof3xnqutugt5c77tlgc
  Stage: 4.75s.  Autoreconf: 0.00s.  Configure: 9.15s.  Build: 12.13s.  Install: 0.59s.  Post-install: 0.04s.  Total: 26.75s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/netcdf-c-4.9.2-zjcd6rbtdnnveof3xnqutugt5c77tlgc
==> Installing py-packaging-24.2-esemrmwodvfnrpxdwjmlthy2boizmt2w [83/91]
==> No binary for py-packaging-24.2-esemrmwodvfnrpxdwjmlthy2boizmt2w found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/c2/c228a6dc5e932d346bc5739379109d49e8853dd8223571c7c5b55260edc0b97f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-24.2-esemrmwodvfnrpxdwjmlthy2boizmt2w
  Stage: 0.48s.  Install: 0.47s.  Post-install: 0.02s.  Total: 1.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-packaging-24.2-esemrmwodvfnrpxdwjmlthy2boizmt2w
==> Installing trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs [84/91]
==> No binary for trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs
  Stage: 38.97s.  Cmake: 10.11s.  Build: 13m 26.60s.  Install: 3.42s.  Post-install: 3.00s.  Total: 14m 22.47s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs
==> Installing py-pyproject-metadata-0.7.1-nt2rqo6s5hdf7iekklmw4k62ye274dd4 [85/91]
==> No binary for py-pyproject-metadata-0.7.1-nt2rqo6s5hdf7iekklmw4k62ye274dd4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-nt2rqo6s5hdf7iekklmw4k62ye274dd4
  Stage: 0.33s.  Install: 0.61s.  Post-install: 0.02s.  Total: 1.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-pyproject-metadata-0.7.1-nt2rqo6s5hdf7iekklmw4k62ye274dd4
==> Installing py-meson-python-0.16.0-fugeehtb2zmpxqok4l57ne6ijtkuhonu [86/91]
==> No binary for py-meson-python-0.16.0-fugeehtb2zmpxqok4l57ne6ijtkuhonu found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/90/9068c17e36c89d6c7ff709fffb2a8a9925e8cd0b02629728e5ceaf2ec505cb5f.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.16.0-fugeehtb2zmpxqok4l57ne6ijtkuhonu
  Stage: 0.39s.  Install: 0.91s.  Post-install: 0.02s.  Total: 1.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-meson-python-0.16.0-fugeehtb2zmpxqok4l57ne6ijtkuhonu
==> Installing py-numpy-2.2.0-3usiso2r6ga4rqkx6nbx3a3mdvkp6mrq [87/91]
==> No binary for py-numpy-2.2.0-3usiso2r6ga4rqkx6nbx3a3mdvkp6mrq found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/14/140dd80ff8981a583a60980be1a655068f8adebf7a45a06a6858c873fcdcd4a0.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-2.2.0-3usiso2r6ga4rqkx6nbx3a3mdvkp6mrq
  Stage: 4.80s.  Install: 49.23s.  Post-install: 0.30s.  Total: 54.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/py-numpy-2.2.0-3usiso2r6ga4rqkx6nbx3a3mdvkp6mrq
==> Installing nlopt-2.9.1-xprqjowow5y2a4bdems4ijfpwpvaux7u [88/91]
==> No binary for nlopt-2.9.1-xprqjowow5y2a4bdems4ijfpwpvaux7u found: installing from source
==> Fetching https://github.com/stevengj/nlopt/archive/v2.9.1.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.9.1-xprqjowow5y2a4bdems4ijfpwpvaux7u
  Stage: 12.83s.  Cmake: 1.50s.  Build: 5.89s.  Install: 0.05s.  Post-install: 0.03s.  Total: 20.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/nlopt-2.9.1-xprqjowow5y2a4bdems4ijfpwpvaux7u
==> Installing platoengine-develop-l35nke2djzgkl2fx2gsn2stobyyojfro [89/91]
==> No binary for platoengine-develop-l35nke2djzgkl2fx2gsn2stobyyojfro found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    '/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/gmake-4.4.1-oiihpzbfgjxr5jcjxyt352tqzbtetiix/bin/make' '-j16'

5 errors found in build log:
     1451    make[2]: Leaving directory '/projects/NT_Morph/engine/build'
     1452    [ 41%] Built target PlatoServices
     1453    [ 41%] Building CXX object apps/services/unittest/CMakeFiles/Plato
             MainUnitTester.dir/Plato_Test_SimpleRocket.cpp.o
     1454    cd /projects/NT_Morph/engine/build/apps/services/unittest && /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13
             .3.0/openmpi-5.0.6-s6xacc7lbx6anwempd4mtjztoqn7brev/bin/mpic++ -DB
             OOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBUILD_I
             N_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP_EN
             ABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DEPENDENCE -DSTK
             _ENABLED -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-ca
             scadelake/gcc-13.3.0/esp-121Lin-3ano4g7i2dzuiaj4czfh3u3qx2pv2lj2/i
             nclude -I/projects/NT_Morph/engine/apps -I/projects/NT_Morph/spack
             /opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/ipopt-3.14.5-y
             qa3t7nymh2ylibygcz3hm55ork6hrvj/include -I/projects/NT_Morph/engin
             e/base/src/analyze -I/projects/NT_Morph/engine/base/src/optimize -
             I/projects/NT_Morph/engine/base/src/operations -I/projects/NT_Morp
             h/engine/base/src/tools -I/projects/NT_Morph/engine/base/src/proxy
              -I/projects/NT_Morph/engine/base/src/models -I/projects/NT_Morph/
             engine/base/src/data_layer -I/projects/NT_Morph/engine/base/src/in
             put_generator -I/projects/NT_Morph/engine/base/src/Filters -I/proj
             ects/NT_Morph/engine/base/src/interface -I/projects/NT_Morph/engin
             e/base/src/geometry/ESP -I/projects/NT_Morph/engine/base/src/Engin
             eInterfaceToPlatoSubproblemLibrary -I/projects/NT_Morph/engine/bas
             e/src/PlatoSubproblemLibrary/Agent -I/projects/NT_Morph/engine/bas
             e/src/PlatoSubproblemLibrary/BoundedSupportFunction -I/projects/NT
             _Morph/engine/base/src/PlatoSubproblemLibrary/DiscreteGlobalOptimi
             zation -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary
             /Example -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibra
             ry/Filter -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibr
             ary/Geometry -I/projects/NT_Morph/engine/base/src/PlatoSubproblemL
             ibrary/Helper -I/projects/NT_Morph/engine/base/src/PlatoSubproblem
             Library/ParameterData -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/SpatialSearching -I/projects/NT_Morph/engine/base/
             src/xtk -I/projects/NT_Morph/engine/apps/services/unittest -I/proj
             ects/NT_Morph/engine/base/src/prune/main -I/projects/NT_Morph/engi
             ne/base/src/support_structure/main -I/projects/NT_Morph/engine/bas
             e/src/DecomposeMesh -I/projects/NT_Morph/engine/apps/services -I/p
             rojects/NT_Morph/engine/apps/services/proxy -I/projects/NT_Morph/e
             ngine/base/src/PlatoSubproblemLibraryInterface -I/projects/NT_Morp
             h/engine/base/src/PlatoSubproblemLibrary/AbstractInterface -I/proj
             ects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/ActivationFun
             ction -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/
             DataLossFunction -I/projects/NT_Morph/engine/base/src/PlatoSubprob
             lemLibrary/DataOrganizer -I/projects/NT_Morph/engine/base/src/Plat
             oSubproblemLibrary/DecisionMetric -I/projects/NT_Morph/engine/base
             /src/PlatoSubproblemLibrary/DistanceVoting -I/projects/NT_Morph/en
             gine/base/src/PlatoSubproblemLibrary/Eigen -I/projects/NT_Morph/en
             gine/base/src/PlatoSubproblemLibrary/Graph -I/projects/NT_Morph/en
             gine/base/src/PlatoSubproblemLibrary/InputOutput -I/projects/NT_Mo
             rph/engine/base/src/PlatoSubproblemLibrary/InvertibleUnitRange -I/
             projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/LearningP
             reprocessor -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLi
             brary/NeighborsSearching -I/projects/NT_Morph/engine/base/src/Plat
             oSubproblemLibrary/NodeSetMatching -I/projects/NT_Morph/engine/bas
             e/src/PlatoSubproblemLibrary/SupervisedLearning -I/projects/NT_Mor
             ph/engine/base/src/PlatoSubproblemLibrary/VectorKernel -isystem /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc
             -13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/include -
             isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-casca
             delake/gcc-13.3.0/boost-1.86.0-fdvfbabo2nadzncflfpqnukfjvjxjxr7/in
             clude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.0
             4-cascadelake/gcc-13.3.0/netcdf-c-4.9.2-zjcd6rbtdnnveof3xnqutugt5c
             77tlgc/include -isystem /projects/NT_Morph/spack/opt/spack/linux-u
             buntu24.04-cascadelake/gcc-13.3.0/hwloc-2.11.1-c24vg2omsracl4e4cl2
             dy7fzlkniwue3/include -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu24.04-cascadelake/gcc-13.3.0/openblas-0.3.28-3r3ob7umz
             lgiggxo2iampego2a3da5bv/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/netlib-lapack-3
             .12.0-cwc6yfhgiulhyjgiqnegrdjk6aywfprw/include -isystem /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/
             metis-5.1.0-p4c4srcqugzwppkdlazyv7u6xsh6gbdd/include -isystem /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-1
             3.3.0/parmetis-4.0.3-okfaqfoxn3ndcfxnmfk3pmffrrxlilgy/include -isy
             stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadel
             ake/gcc-13.3.0/zlib-1.3.1-gu4egx466spvhmcxmqr5fpodishbjnta/include
              -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cas
             cadelake/gcc-13.3.0/parallel-netcdf-1.14.0-j7dxq4hxjay34o3raem6r6e
             rdoo546t5/include -isystem /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu24.04-cascadelake/gcc-13.3.0/cgns-4.4.0-2d4wdpzpnwazpb2rom
             u3fhtsyyfbvcpj/include -isystem /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu24.04-cascadelake/gcc-13.3.0/googletest-1.15.2-f7rzo7
             g7ycz4k5run5qrhiwsyfvxxjjr/include -march=skylake-avx512 -mtune=sk
             ylake-avx512   -fPIC -fpermissive -lgfortran -O2 -g -DNDEBUG -marc
             h=skylake-avx512 -mtune=skylake-avx512 -MD -MT apps/services/unitt
             est/CMakeFiles/PlatoMainUnitTester.dir/Plato_Test_SimpleRocket.cpp
             .o -MF CMakeFiles/PlatoMainUnitTester.dir/Plato_Test_SimpleRocket.
             cpp.o.d -o CMakeFiles/PlatoMainUnitTester.dir/Plato_Test_SimpleRoc
             ket.cpp.o -c /projects/NT_Morph/engine/apps/services/unittest/Plat
             o_Test_SimpleRocket.cpp
     1455    In file included from /projects/NT_Morph/engine/apps/services/unit
             test/Plato_Test_Hessian.cpp:51:
     1456    /projects/NT_Morph/engine/apps/services/unittest/Plato_UnitTestUti
             ls.hpp: In function 'void PlatoTest::printVector(const Plato::Vect
             or<ScalarType, OrdinalType>&)':
  >> 1457    /projects/NT_Morph/engine/apps/services/unittest/Plato_UnitTestUti
             ls.hpp:70:27: error: 'setprecision' is not a member of 'std'
     1458       70 |         std::cout << std::setprecision(10) << "X(" << tInd
             ex << ") = " << aInput[tIndex] << "\n" << std::flush;
     1459          |                           ^~~~~~~~~~~~
     1460    /projects/NT_Morph/engine/apps/services/unittest/Plato_UnitTestUti
             ls.hpp:61:1: note: 'std::setprecision' is defined in header '<ioma
             nip>'; did you forget to '#include <iomanip>'?
     1461       60 | #include <Plato_FreeFunctions.hpp>
     1462      +++ |+#include <iomanip>
     1463       61 |
     1464    /projects/NT_Morph/engine/apps/services/unittest/Plato_UnitTestUti
             ls.hpp: In function 'void PlatoTest::printMultiVector(const Plato:
             :MultiVector<ScalarType, OrdinalType>&)':
  >> 1465    /projects/NT_Morph/engine/apps/services/unittest/Plato_UnitTestUti
             ls.hpp:82:31: error: 'setprecision' is not a member of 'std'
     1466       82 |             std::cout << std::setprecision(10) << "X(" << 
             tVectorIndex << ", " << tElementIndex << ") = "
     1467          |                               ^~~~~~~~~~~~
     1468    /projects/NT_Morph/engine/apps/services/unittest/Plato_UnitTestUti
             ls.hpp:82:31: note: 'std::setprecision' is defined in header '<iom
             anip>'; did you forget to '#include <iomanip>'?
  >> 1469    make[2]: *** [apps/services/unittest/CMakeFiles/PlatoMainUnitTeste
             r.dir/build.make:208: apps/services/unittest/CMakeFiles/PlatoMainU
             nitTester.dir/Plato_Test_Hessian.cpp.o] Error 1
     1470    make[2]: *** Waiting for unfinished jobs....
     1471    /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/g
             cc-13.3.0/gmake-4.4.1-oiihpzbfgjxr5jcjxyt352tqzbtetiix/bin/make  -
             f apps/alpso_proxy/CMakeFiles/ProxyALPSO.dir/build.make apps/alpso
             _proxy/CMakeFiles/ProxyALPSO.dir/depend
     1472    make[2]: Entering directory '/projects/NT_Morph/engine/build'
     1473    cd /projects/NT_Morph/engine/build && /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/cmake-3.31.2-u375b
             fb4d3q3o4nqo34ka5rv7mh6rztd/bin/cmake -E cmake_depends "Unix Makef
             iles" /projects/NT_Morph/engine /projects/NT_Morph/engine/apps/alp
             so_proxy /projects/NT_Morph/engine/build /projects/NT_Morph/engine
             /build/apps/alpso_proxy /projects/NT_Morph/engine/build/apps/alpso
             _proxy/CMakeFiles/ProxyALPSO.dir/DependInfo.cmake "--color="
     1474    make[2]: Leaving directory '/projects/NT_Morph/engine/build'
     1475    /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/g
             cc-13.3.0/gmake-4.4.1-oiihpzbfgjxr5jcjxyt352tqzbtetiix/bin/make  -
             f apps/alpso_proxy/CMakeFiles/ProxyALPSO.dir/build.make apps/alpso
             _proxy/CMakeFiles/ProxyALPSO.dir/build

     ...

     1819                     from /usr/include/c++/13/iostream:41,
     1820                     from /projects/NT_Morph/engine/base/src/input_gen
             erator/XMLGeneratorParseConstraint.cpp:7:
     1821    /usr/include/c++/13/bits/basic_string.h:3637:5: note: declared her
             e
     1822     3637 |     operator+(basic_string<_CharT, _Traits, _Alloc>&& __lh
             s,
     1823          |     ^~~~~~~~
     1824    make[2]: Leaving directory '/projects/NT_Morph/engine/build'
  >> 1825    make[1]: *** [CMakeFiles/Makefile2:2854: apps/services/unittest/CM
             akeFiles/PlatoMainUnitTester.dir/all] Error 2
     1826    make[1]: *** Waiting for unfinished jobs....
     1827    [ 46%] Building CXX object base/src/input_generator/CMakeFiles/XML
             Generator.dir/XMLGeneratorParserUtilities.cpp.o
     1828    cd /projects/NT_Morph/engine/build/base/src/input_generator && /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-
             13.3.0/openmpi-5.0.6-s6xacc7lbx6anwempd4mtjztoqn7brev/bin/mpic++ -
             DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBUILD
             _IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP_
             ENABLED -DKOKKOS_DEPENDENCE -DSTK_ENABLED -DUSING_OPEN_MPI -I/proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13
             .3.0/esp-121Lin-3ano4g7i2dzuiaj4czfh3u3qx2pv2lj2/include -I/projec
             ts/NT_Morph/engine/apps -I/projects/NT_Morph/spack/opt/spack/linux
             -ubuntu24.04-cascadelake/gcc-13.3.0/ipopt-3.14.5-yqa3t7nymh2ylibyg
             cz3hm55ork6hrvj/include -I/projects/NT_Morph/engine/base/src/analy
             ze -I/projects/NT_Morph/engine/base/src/optimize -I/projects/NT_Mo
             rph/engine/base/src/operations -I/projects/NT_Morph/engine/base/sr
             c/tools -I/projects/NT_Morph/engine/base/src/proxy -I/projects/NT_
             Morph/engine/base/src/models -I/projects/NT_Morph/engine/base/src/
             data_layer -I/projects/NT_Morph/engine/base/src/input_generator -I
             /projects/NT_Morph/engine/base/src/Filters -I/projects/NT_Morph/en
             gine/base/src/interface -I/projects/NT_Morph/engine/base/src/geome
             try/ESP -I/projects/NT_Morph/engine/base/src/EngineInterfaceToPlat
             oSubproblemLibrary -I/projects/NT_Morph/engine/base/src/PlatoSubpr
             oblemLibrary/Agent -I/projects/NT_Morph/engine/base/src/PlatoSubpr
             oblemLibrary/BoundedSupportFunction -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/DiscreteGlobalOptimization -I/projec
             ts/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Example -I/proj
             ects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Filter -I/pro
             jects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Geometry -I/
             projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Helper -I
             /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Paramete
             rData -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/
             SpatialSearching -I/projects/NT_Morph/engine/base/src/xtk -I/proje
             cts/NT_Morph/engine/apps/services/unittest -I/projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/jsoncpp-1.9
             .6-36gjw6thg32qa7a3byfqmzkcbp7qmy4x/include -isystem /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/tri
             linos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/include -isystem /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-
             13.3.0/netcdf-c-4.9.2-zjcd6rbtdnnveof3xnqutugt5c77tlgc/include -is
             ystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascade
             lake/gcc-13.3.0/boost-1.86.0-fdvfbabo2nadzncflfpqnukfjvjxjxr7/incl
             ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-
             cascadelake/gcc-13.3.0/hwloc-2.11.1-c24vg2omsracl4e4cl2dy7fzlkniwu
             e3/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u24.04-cascadelake/gcc-13.3.0/openblas-0.3.28-3r3ob7umzlgiggxo2iam
             pego2a3da5bv/include -isystem /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu24.04-cascadelake/gcc-13.3.0/netlib-lapack-3.12.0-cwc6y
             fhgiulhyjgiqnegrdjk6aywfprw/include -isystem /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/metis-5.1.0
             -p4c4srcqugzwppkdlazyv7u6xsh6gbdd/include -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/parme
             tis-4.0.3-okfaqfoxn3ndcfxnmfk3pmffrrxlilgy/include -isystem /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.
             3.0/zlib-1.3.1-gu4egx466spvhmcxmqr5fpodishbjnta/include -isystem /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-13.3.0/parallel-netcdf-1.14.0-j7dxq4hxjay34o3raem6r6erdoo546t5/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.
             04-cascadelake/gcc-13.3.0/cgns-4.4.0-2d4wdpzpnwazpb2romu3fhtsyyfbv
             cpj/include -march=skylake-avx512 -mtune=skylake-avx512   -fPIC -f
             permissive -lgfortran -O2 -g -DNDEBUG -march=skylake-avx512 -mtune
             =skylake-avx512 -MD -MT base/src/input_generator/CMakeFiles/XMLGen
             erator.dir/XMLGeneratorParserUtilities.cpp.o -MF CMakeFiles/XMLGen
             erator.dir/XMLGeneratorParserUtilities.cpp.o.d -o CMakeFiles/XMLGe
             nerator.dir/XMLGeneratorParserUtilities.cpp.o -c /projects/NT_Morp
             h/engine/base/src/input_generator/XMLGeneratorParserUtilities.cpp
     1829    [ 46%] Linking CXX executable PlatoMain
     1830    cd /projects/NT_Morph/engine/build/apps/services && /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/cmak
             e-3.31.2-u375bfb4d3q3o4nqo34ka5rv7mh6rztd/bin/cmake -E cmake_link_
             script CMakeFiles/PlatoMain.dir/link.txt --verbose=1
     1831    /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/g
             cc-13.3.0/openmpi-5.0.6-s6xacc7lbx6anwempd4mtjztoqn7brev/bin/mpic+
             +  -march=skylake-avx512 -mtune=skylake-avx512   -fPIC -fpermissiv
             e -lgfortran -O2 -g -DNDEBUG -DKOKKOS_DEPENDENCE -march=skylake-av
             x512 -mtune=skylake-avx512 -Wl,--dependency-file=CMakeFiles/PlatoM
             ain.dir/link.d CMakeFiles/PlatoMain.dir/Plato_Main.cpp.o CMakeFile
             s/PlatoMain.dir/PlatoApp.cpp.o -o PlatoMain  -Wl,-rpath,/projects/
             NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/
             ipopt-3.14.5-yqa3t7nymh2ylibygcz3hm55ork6hrvj/lib:/projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-
             1.86.0-fdvfbabo2nadzncflfpqnukfjvjxjxr7/lib:/projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.
             0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib:/projects/NT_Morph/spack/
             opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/cgns-4.4.0-2d4w
             dpzpnwazpb2romu3fhtsyyfbvcpj/lib:/projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu24.04-cascadelake/gcc-13.3.0/netcdf-c-4.9.2-zjcd6rbt
             dnnveof3xnqutugt5c77tlgc/lib:/projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu24.04-cascadelake/gcc-13.3.0/parallel-netcdf-1.14.0-j7dx
             q4hxjay34o3raem6r6erdoo546t5/lib:/projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu24.04-cascadelake/gcc-13.3.0/parmetis-4.0.3-okfaqfox
             n3ndcfxnmfk3pmffrrxlilgy/lib:/projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu24.04-cascadelake/gcc-13.3.0/metis-5.1.0-p4c4srcqugzwppk
             dlazyv7u6xsh6gbdd/lib:/projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu24.04-cascadelake/gcc-13.3.0/zlib-1.3.1-gu4egx466spvhmcxmqr5fpo
             dishbjnta/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04
             -cascadelake/gcc-13.3.0/netlib-lapack-3.12.0-cwc6yfhgiulhyjgiqnegr
             djk6aywfprw/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.
             04-cascadelake/gcc-13.3.0/openblas-0.3.28-3r3ob7umzlgiggxo2iampego
             2a3da5bv/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-
             cascadelake/gcc-13.3.0/hwloc-2.11.1-c24vg2omsracl4e4cl2dy7fzlkniwu
             e3/lib::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             :::::::::: /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-ca
             scadelake/gcc-13.3.0/ipopt-3.14.5-yqa3t7nymh2ylibygcz3hm55ork6hrvj
             /lib/libipopt.so ../../base/src/tools/libPlatoParser.a ../../base/
             src/tools/libPlatoExceptions.a ../../base/src/tools/libPlatoConsol
             e.a ../../base/src/analyze/libPlatoAnalyze.a ../../base/src/data_l
             ayer/libPlatoDataLayer.a ../../base/src/Filters/libPlatoFilters.a 
             ../../base/src/interface/libPlatoInterface.a ../../base/src/models
             /libPlatoPenaltyModels.a ../../base/src/optimize/libPlatoOptimizer
             .a ../../base/src/proxy/libPlatoProxy.a ../../base/src/PlatoSubpro
             blemLibrary/Agent/libPlatoPSLAgent.a ../../base/src/PlatoSubproble
             mLibraryInterface/libPlatoPlatoKernelLibraryInterface.a ../../base
             /src/PlatoSubproblemLibrary/SpatialSearching/libPlatoPSLSpatialSea
             rching.a ../../base/src/PlatoSubproblemLibrary/AbstractInterface/l
             ibPlatoPSLAbstractInterface.a ../../base/src/PlatoSubproblemLibrar
             y/BoundedSupportFunction/libPlatoPSLBoundedSupportFunction.a ../..
             /base/src/PlatoSubproblemLibrary/DiscreteGlobalOptimization/libPla
             toPSLDiscreteGlobalOptimization.a ../../base/src/PlatoSubproblemLi
             brary/Example/libPlatoPSLExample.a ../../base/src/PlatoSubproblemL
             ibrary/Filter/libPlatoPSLFilter.a ../../base/src/PlatoSubproblemLi
             brary/Geometry/libPlatoPSLGeometry.a ../../base/src/PlatoSubproble
             mLibrary/Helper/libPlatoPSLHelper.a ../../base/src/PlatoSubproblem
             Library/ParameterData/libPlatoPSLParameterData.a ../../base/src/op
             erations/libPlatoOperations.a ../../base/src/operations/libPlatoOp
             erations.a ../../base/src/prune/main/libPrune.a ../../base/src/geo
             metry/ESP/libPlatoGeometryESP.a ../../base/src/geometry/ESP/libPla
             toGeometryESP.a ../../base/src/support_structure/main/libSupportSt
             ructureLib.a ../../base/src/DecomposeMesh/libPlatoDecomposeMesh.a 
             ../../base/src/DecomposeMesh/libPlatoDecomposeMesh.a /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/ipo
             pt-3.14.5-yqa3t7nymh2ylibygcz3hm55ork6hrvj/lib/libipopt.so ../../b
             ase/src/tools/libPlatoParser.a ../../base/src/tools/libPlatoExcept
             ions.a ../../base/src/tools/libPlatoConsole.a ../../base/src/analy
             ze/libPlatoAnalyze.a ../../base/src/data_layer/libPlatoDataLayer.a
              ../../base/src/Filters/libPlatoFilters.a ../../base/src/interface
             /libPlatoInterface.a ../../base/src/models/libPlatoPenaltyModels.a
              ../../base/src/optimize/libPlatoOptimizer.a ../../base/src/proxy/
             libPlatoProxy.a ../../base/src/PlatoSubproblemLibrary/Agent/libPla
             toPSLAgent.a ../../base/src/PlatoSubproblemLibraryInterface/libPla
             toPlatoKernelLibraryInterface.a ../../base/src/PlatoSubproblemLibr
             ary/SpatialSearching/libPlatoPSLSpatialSearching.a ../../base/src/
             PlatoSubproblemLibrary/AbstractInterface/libPlatoPSLAbstractInterf
             ace.a ../../base/src/PlatoSubproblemLibrary/BoundedSupportFunction
             /libPlatoPSLBoundedSupportFunction.a ../../base/src/PlatoSubproble
             mLibrary/DiscreteGlobalOptimization/libPlatoPSLDiscreteGlobalOptim
             ization.a ../../base/src/PlatoSubproblemLibrary/Example/libPlatoPS
             LExample.a ../../base/src/PlatoSubproblemLibrary/Filter/libPlatoPS
             LFilter.a ../../base/src/PlatoSubproblemLibrary/Geometry/libPlatoP
             SLGeometry.a ../../base/src/PlatoSubproblemLibrary/Helper/libPlato
             PSLHelper.a ../../base/src/PlatoSubproblemLibrary/ParameterData/li
             bPlatoPSLParameterData.a ../../base/src/operations/libPlatoOperati
             ons.a ../../base/src/operations/libPlatoOperations.a ../../base/sr
             c/prune/main/libPrune.a ../../base/src/geometry/ESP/libPlatoGeomet
             ryESP.a ../../base/src/geometry/ESP/libPlatoGeometryESP.a ../../ba
             se/src/support_structure/main/libSupportStructureLib.a ../../base/
             src/DecomposeMesh/libPlatoDecomposeMesh.a ../../base/src/Decompose
             Mesh/libPlatoDecomposeMesh.a ../../base/src/Filters/libPlatoFilter
             s.a ../../base/src/data_layer/libPlatoDataLayer.a ../../base/src/t
             ools/libPlatoParser.a ../../base/src/tools/libPlatoExceptions.a ..
             /../base/src/tools/libPlatoConsole.a /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/ipopt-3.14.5-yqa3t7
             nymh2ylibygcz3hm55ork6hrvj/lib/libipopt.so ../../base/src/analyze/
             libPlatoAnalyze.a libPlatoApp.a /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-1.86.0-fdvfbabo2na
             dzncflfpqnukfjvjxjxr7/lib/libboost_serialization.so.1.86.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3
             .0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libmuelu-a
             dapters.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.
             04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rg
             k6ooy7vs/lib/libmuelu.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec
             5gurayd47ft2rgk6ooy7vs/lib/libpercept.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-1
             5.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libstk_emend.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc
             -13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libst
             k_balance_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd4
             7ft2rgk6ooy7vs/lib/libstk_tools_lib.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.
             0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libstk_transfer_utils_lib
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-casc
             adelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7v
             s/lib/libstk_io_util.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5
             gurayd47ft2rgk6ooy7vs/lib/libstk_io.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.
             0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libstk_mesh_base.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/g
             cc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/lib
             stk_transfer.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47
             ft2rgk6ooy7vs/lib/libstk_search.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-
             mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libstk_topology.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13
             .3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libstk_e
             xpreval.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.
             04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rg
             k6ooy7vs/lib/libstk_math.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owt
             sec5gurayd47ft2rgk6ooy7vs/lib/libstk_coupling.so.15.0 /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/tr
             ilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libstk_util_com
             mand_line.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             4.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2
             rgk6ooy7vs/lib/libstk_util_diag.so.15.0 /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-
             mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libstk_util_registry.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/g
             cc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/lib
             stk_util_env.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47
             ft2rgk6ooy7vs/lib/libstk_util_parallel.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-
             15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libstk_util_util.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelak
             e/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/
             libintrepid2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47
             ft2rgk6ooy7vs/lib/libintrepid.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-md
             i5owtsec5gurayd47ft2rgk6ooy7vs/lib/libifpack2.so.15.0 /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/tr
             ilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libanasazitpetr
             a.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cas
             cadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7
             vs/lib/libModeLaplace.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec
             5gurayd47ft2rgk6ooy7vs/lib/libanasaziepetra.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/tril
             inos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libanasazi.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake
             /gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/l
             ibmapvarlib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47f
             t2rgk6ooy7vs/lib/libsuplib_cpp.so.15.0 /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-m
             di5owtsec5gurayd47ft2rgk6ooy7vs/lib/libsuplib_c.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/
             trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libsuplib.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadel
             ake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/li
             b/libsupes.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft
             2rgk6ooy7vs/lib/libaprepro_lib.so.15.0 /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-m
             di5owtsec5gurayd47ft2rgk6ooy7vs/lib/libchaco.so.15.0 /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/tri
             linos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libio_info_lib.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascad
             elake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/
             lib/libIonit.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47
             ft2rgk6ooy7vs/lib/libIotr.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5ow
             tsec5gurayd47ft2rgk6ooy7vs/lib/libIohb.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-
             15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libIogs.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.
             3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libIotm.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascad
             elake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/
             lib/libIogn.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47f
             t2rgk6ooy7vs/lib/libIovs.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owt
             sec5gurayd47ft2rgk6ooy7vs/lib/libIonull.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos
             -15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libIocgns.so.15.0 /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-
             13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libIop
             g.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cas
             cadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7
             vs/lib/libIoexnl.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gura
             yd47ft2rgk6ooy7vs/lib/libIoex.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-md
             i5owtsec5gurayd47ft2rgk6ooy7vs/lib/libIoss.so.15.0 /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/cgns-
             4.4.0-2d4wdpzpnwazpb2romu3fhtsyyfbvcpj/lib/libcgns.so /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/tr
             ilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libnemesis.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadela
             ke/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib
             /libexoIIv2for32.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gura
             yd47ft2rgk6ooy7vs/lib/libexodus_for.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.
             0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libexodus.so.15.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3
             .0/netcdf-c-4.9.2-zjcd6rbtdnnveof3xnqutugt5c77tlgc/lib/libnetcdf.s
             o /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake
             /gcc-13.3.0/parallel-netcdf-1.14.0-j7dxq4hxjay34o3raem6r6erdoo546t
             5/lib/libpnetcdf.so /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47f
             t2rgk6ooy7vs/lib/libamesos2.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5
             owtsec5gurayd47ft2rgk6ooy7vs/lib/libtacho.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilin
             os-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libbelosxpetra.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadela
             ke/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib
             /libbelostpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5guray
             d47ft2rgk6ooy7vs/lib/libbelosepetra.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.
             0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libbelos.so.15.0 /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.
             0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libml.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelak
             e/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/
             libifpack.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             4.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2
             rgk6ooy7vs/lib/libzoltan2.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5ow
             tsec5gurayd47ft2rgk6ooy7vs/lib/libpamgen_extras.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/
             trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libpamgen.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadel
             ake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/li
             b/libamesos.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47f
             t2rgk6ooy7vs/lib/libgaleri-xpetra.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.
             0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libgaleri-epetra.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc
             -13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libaz
             tecoo.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04
             -cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6
             ooy7vs/lib/libxpetra-sup.so.15.0 /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owt
             sec5gurayd47ft2rgk6ooy7vs/lib/libxpetra.so.15.0 /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos
             -15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libtrilinosss.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/
             gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/li
             btpetraext.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft
             2rgk6ooy7vs/lib/libtpetrainout.so.15.0 /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-m
             di5owtsec5gurayd47ft2rgk6ooy7vs/lib/libtpetra.so.15.0 /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/tr
             ilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libtpetraclassi
             c.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cas
             cadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7
             vs/lib/libkokkostsqr.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5
             gurayd47ft2rgk6ooy7vs/lib/libepetraext.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-
             15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libtriutils.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc
             -13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libsh
             ards.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-
             cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6o
             oy7vs/lib/libzoltan.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-13.3.0/parmetis-4.0.3-okfaqfoxn3ndc
             fxnmfk3pmffrrxlilgy/lib/libparmetis.so /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/metis-5.1.0-p4c4s
             rcqugzwppkdlazyv7u6xsh6gbdd/lib/libmetis.so -lm /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zlib-1.3
             .1-gu4egx466spvhmcxmqr5fpodishbjnta/lib/libz.so /projects/NT_Morph
             /spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos
             -15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libepetra.so.15.0 /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-
             13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libmin
             itensor.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.
             04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rg
             k6ooy7vs/lib/libsacado.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtse
             c5gurayd47ft2rgk6ooy7vs/lib/libkokkoskernels.so.15.0 /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/met
             is-5.1.0-p4c4srcqugzwppkdlazyv7u6xsh6gbdd/lib/libmetis.so /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.
             0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libteuchosk
             okkoscomm.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             4.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2
             rgk6ooy7vs/lib/libteuchoskokkoscompat.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-1
             5.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libteuchosremainder.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadel
             ake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/li
             b/libteuchosnumerics.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu24.04-cascadelake/gcc-13.3.0/netlib-lapack-3.12.0-cwc6yf
             hgiulhyjgiqnegrdjk6aywfprw/lib/liblapack.so /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/openblas-0.3
             .28-3r3ob7umzlgiggxo2iampego2a3da5bv/lib/libopenblas.so /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/
             trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libteuchoscom
             m.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cas
             cadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7
             vs/lib/libteuchosparameterlist.so.15.0 /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-m
             di5owtsec5gurayd47ft2rgk6ooy7vs/lib/libteuchosparser.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13
             .3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libteuch
             oscore.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.0
             4-cascadelake/gcc-13.3.0/boost-1.86.0-fdvfbabo2nadzncflfpqnukfjvjx
             jxr7/lib/libboost_stacktrace_from_exception-mt.so /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-
             1.86.0-fdvfbabo2nadzncflfpqnukfjvjxjxr7/lib/libboost_stacktrace_fr
             om_exception.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.
             04-cascadelake/gcc-13.3.0/boost-1.86.0-fdvfbabo2nadzncflfpqnukfjvj
             xjxr7/lib/libboost_filesystem-mt.so /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-1.86.0-fdvfbab
             o2nadzncflfpqnukfjvjxjxr7/lib/libboost_filesystem.so /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/boo
             st-1.86.0-fdvfbabo2nadzncflfpqnukfjvjxjxr7/lib/libboost_graph-mt.s
             o /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake
             /gcc-13.3.0/boost-1.86.0-fdvfbabo2nadzncflfpqnukfjvjxjxr7/lib/libb
             oost_graph.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04
             -cascadelake/gcc-13.3.0/boost-1.86.0-fdvfbabo2nadzncflfpqnukfjvjxj
             xr7/lib/libboost_program_options-mt.so /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-1.86.0-fdvf
             babo2nadzncflfpqnukfjvjxjxr7/lib/libboost_program_options.so /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13
             .3.0/boost-1.86.0-fdvfbabo2nadzncflfpqnukfjvjxjxr7/lib/libboost_re
             gex-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cas
             cadelake/gcc-13.3.0/boost-1.86.0-fdvfbabo2nadzncflfpqnukfjvjxjxr7/
             lib/libboost_regex.so /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu24.04-cascadelake/gcc-13.3.0/boost-1.86.0-fdvfbabo2nadzncflfpqn
             ukfjvjxjxr7/lib/libboost_serialization-mt.so /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-1.86.
             0-fdvfbabo2nadzncflfpqnukfjvjxjxr7/lib/libboost_serialization.so /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-13.3.0/boost-1.86.0-fdvfbabo2nadzncflfpqnukfjvjxjxr7/lib/libboos
             t_wserialization-mt.so /projects/NT_Morph/spack/opt/spack/linux-ub
             untu24.04-cascadelake/gcc-13.3.0/boost-1.86.0-fdvfbabo2nadzncflfpq
             nukfjvjxjxr7/lib/libboost_wserialization.so /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-1.86.0
             -fdvfbabo2nadzncflfpqnukfjvjxjxr7/lib/libboost_stacktrace_addr2lin
             e-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-casca
             delake/gcc-13.3.0/boost-1.86.0-fdvfbabo2nadzncflfpqnukfjvjxjxr7/li
             b/libboost_stacktrace_addr2line.so /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-1.86.0-fdvfbabo
             2nadzncflfpqnukfjvjxjxr7/lib/libboost_stacktrace_backtrace-mt.so /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-13.3.0/boost-1.86.0-fdvfbabo2nadzncflfpqnukfjvjxjxr7/lib/libboos
             t_stacktrace_backtrace.so /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu24.04-cascadelake[ 46%] Building CXX object base/src/input_
             generator/CMakeFiles/XMLGenerator.dir/XMLGeneratorServiceMetadata.
             cpp.o

     ...

     6484    [ 91%] Linking CXX executable PlatoXMLGenerator_UnitTester
     6485    cd /projects/NT_Morph/engine/build/base/src/input_generator/unitte
             st && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascade
             lake/gcc-13.3.0/cmake-3.31.2-u375bfb4d3q3o4nqo34ka5rv7mh6rztd/bin/
             cmake -E cmake_link_script CMakeFiles/PlatoXMLGenerator_UnitTester
             .dir/link.txt --verbose=1
     6486    /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/g
             cc-13.3.0/openmpi-5.0.6-s6xacc7lbx6anwempd4mtjztoqn7brev/bin/mpic+
             +  -march=skylake-avx512 -mtune=skylake-avx512   -fPIC -fpermissiv
             e -lgfortran -O2 -g -DNDEBUG -DKOKKOS_DEPENDENCE -march=skylake-av
             x512 -mtune=skylake-avx512 -Wl,--dependency-file=CMakeFiles/PlatoX
             MLGenerator_UnitTester.dir/link.d CMakeFiles/PlatoXMLGenerator_Uni
             tTester.dir/__/XMLGenerator.cpp.o CMakeFiles/PlatoXMLGenerator_Uni
             tTester.dir/XMLGenerator_UnitMain.cpp.o CMakeFiles/PlatoXMLGenerat
             or_UnitTester.dir/XMLGenerator_UnitTester.cpp.o CMakeFiles/PlatoXM
             LGenerator_UnitTester.dir/UnitTesterTools_UnitTester.cpp.o CMakeFi
             les/PlatoXMLGenerator_UnitTester.dir/Plato_Test_XMLGenerator.cpp.o
              CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGeneratorSrom_Unit
             Tester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGenera
             torPrune_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.
             dir/XMLGeneratorLaunch_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerat
             or_UnitTester.dir/XMLGeneratorDefineFile_UnitTester.cpp.o CMakeFil
             es/PlatoXMLGenerator_UnitTester.dir/XMLGeneratorDakotaDriver_UnitT
             ester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGenerat
             orLaunchScript_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitT
             ester.dir/XMLGeneratorParseMetaData_UnitTester.cpp.o CMakeFiles/Pl
             atoXMLGenerator_UnitTester.dir/XMLGeneratorInterfaceFile_UnitTeste
             r.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGeneratorAu
             gLagCriterion_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTe
             ster.dir/XMLGeneratorRandomInterfaceFile_UnitTester.cpp.o CMakeFil
             es/PlatoXMLGenerator_UnitTester.dir/XMLGeneratorPlatoMainInputDeck
             File_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/
             XMLGeneratorPlatoMainOperationFile_UnitTester.cpp.o CMakeFiles/Pla
             toXMLGenerator_UnitTester.dir/XMLGeneratorPlatoAnalyzeInputFile_Un
             itTester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGene
             ratorPlatoAnalyzeOperationsFile_UnitTester.cpp.o CMakeFiles/PlatoX
             MLGenerator_UnitTester.dir/XMLGeneratorXTKInputDeck_UnitTester.cpp
             .o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGeneratorXTKOper
             ationFile_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester
             .dir/XMLGeneratorManufacturingCriteria_UnitTester.cpp.o CMakeFiles
             /PlatoXMLGenerator_UnitTester.dir/XMLGeneratorAnalyzeInputDeckDefi
             nitions_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.d
             ir/__/XMLGeneratorProblem.cpp.o CMakeFiles/PlatoXMLGenerator_UnitT
             ester.dir/__/XMLGeneratorParseRun.cpp.o CMakeFiles/PlatoXMLGenerat
             or_UnitTester.dir/__/XMLGeneratorUtilities.cpp.o CMakeFiles/PlatoX
             MLGenerator_UnitTester.dir/__/XMLGeneratorDataStruct.cpp.o CMakeFi
             les/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorParseBlock.cpp
             .o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorPars
             eLoads.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGen
             eratorParseOutput.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.di
             r/__/XMLGeneratorRunMetadata.cpp.o CMakeFiles/PlatoXMLGenerator_Un
             itTester.dir/__/XMLGeneratorParseAssembly.cpp.o CMakeFiles/PlatoXM
             LGenerator_UnitTester.dir/__/XMLGeneratorParseScenario.cpp.o CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorParseService
             s.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGenerato
             rParseMaterial.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/_
             _/XMLGeneratorParseCriteria.cpp.o CMakeFiles/PlatoXMLGenerator_Uni
             tTester.dir/__/XMLGeneratorOutputMetadata.cpp.o CMakeFiles/PlatoXM
             LGenerator_UnitTester.dir/__/XMLGeneratorParseObjective.cpp.o CMak
             eFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorOutputUtili
             ties.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGener
             atorStagesUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.
             dir/__/XMLGeneratorParserUtilities.cpp.o CMakeFiles/PlatoXMLGenera
             tor_UnitTester.dir/__/XMLGeneratorParseConstraint.cpp.o CMakeFiles
             /PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorServiceMetadata.c
             pp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorPr
             oblemUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/_
             _/XMLGeneratorServiceUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_
             UnitTester.dir/__/XMLGeneratorParseUncertainty.cpp.o CMakeFiles/Pl
             atoXMLGenerator_UnitTester.dir/__/XMLGeneratorScenarioMetadata.cpp
             .o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorPlat
             oXTKInputFile.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__
             /XMLGeneratorConstraintMetadata.cpp.o CMakeFiles/PlatoXMLGenerator
             _UnitTester.dir/__/XMLGeneratorSharedDataUtilities.cpp.o CMakeFile
             s/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorPerformersUtilit
             ies.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGenera
             torUncertaintyMetadata.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTest
             er.dir/__/XMLGeneratorDefinesFileUtilities.cpp.o CMakeFiles/PlatoX
             MLGenerator_UnitTester.dir/__/XMLGeneratorPlatoXTKOperationFile.cp
             p.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorPla
             toAnalyzeUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.d
             ir/__/XMLGeneratorLaunchUtilities.cpp.o CMakeFiles/PlatoXMLGenerat
             or_UnitTester.dir/__/XMLGeneratorInterfaceFileUtilities.cpp.o CMak
             eFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorGradBasedOp
             timizerOptions.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/_
             _/XMLGeneratorStagesOperationsUtilities.cpp.o CMakeFiles/PlatoXMLG
             enerator_UnitTester.dir/__/XMLGeneratorMaterialFunctionInterface.c
             pp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorPl
             atoESPInputFileUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTe
             ster.dir/__/XMLGeneratorPlatoMainInputFileUtilities.cpp.o CMakeFil
             es/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorParseOptimizati
             onParameters.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/
             XMLGeneratorAnalyzeLoadFunctionInterface.cpp.o CMakeFiles/PlatoXML
             Generator_UnitTester.dir/__/XMLGeneratorRandomInterfaceFileUtiliti
             es.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGenerat
             orAnalyzeMaterialModelUtilities.cpp.o CMakeFiles/PlatoXMLGenerator
             _UnitTester.dir/__/XMLGeneratorOptimizationParametersMetadata.cpp.
             o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorPlato
             ESPOperationsFileUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_Unit
             Tester.dir/__/XMLGeneratorPlatoMainOperationFileUtilities.cpp.o CM
             akeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorParseEsse
             ntialBoundaryCondition.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTest
             er.dir/__/XMLGeneratorAnalyzeLoadTagFunctionInterface.cpp.o CMakeF
             iles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorParseMethodIn
             putOptionsUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.
             dir/__/XMLGeneratorPlatoAnalyzeOperationsFileUtilities.cpp.o CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorLaunchScript
             Utilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XML
             GeneratorPlatoMainConstraintValueOperationInterface.cpp.o CMakeFil
             es/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorPlatoMainConstr
             aintGradientOperationInterface.cpp.o CMakeFiles/PlatoXMLGenerator_
             UnitTester.dir/__/metadata/XMLGeneratorLinearSolverMetadata.cpp.o 
             CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenerato
             rInverseProblem.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/
             __/analyze/XMLGeneratorSupportedCriteria.cpp.o CMakeFiles/PlatoXML
             Generator_UnitTester.dir/__/analyze/XMLGeneratorFactoryCriterion.c
             pp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGen
             eratorCriterionEvaluatorEnsemble.cpp.o CMakeFiles/PlatoXMLGenerato
             r_UnitTester.dir/__/analyze/XMLGeneratorCriterionEvaluatorObjectiv
             e.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XML
             GeneratorCriterionEvaluatorConstraint.cpp.o CMakeFiles/PlatoXMLGen
             erator_UnitTester.dir/__/analyze/XMLGeneratorCriterionEvaluatorMul
             tiScenarios.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/a
             nalyze/XMLGeneratorCriterionEvaluatorSingleConstraint.cpp.o CMakeF
             iles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorCrite
             rionEvaluatorWeightedSumObjective.cpp.o CMakeFiles/PlatoXMLGenerat
             or_UnitTester.dir/__/analyze/XMLGeneratorCriterionBase.cpp.o CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorCrit
             erionMass.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/ana
             lyze/XMLGeneratorCriterionPnorm.cpp.o CMakeFiles/PlatoXMLGenerator
             _UnitTester.dir/__/analyze/XMLGeneratorCriterionVolume.cpp.o CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorCrit
             erionInverse.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/
             analyze/XMLGeneratorCriterionUtilities.cpp.o CMakeFiles/PlatoXMLGe
             nerator_UnitTester.dir/__/analyze/XMLGeneratorCriterionStateMisfit
             .cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLG
             eneratorCriterionDisplacement.cpp.o CMakeFiles/PlatoXMLGenerator_U
             nitTester.dir/__/analyze/XMLGeneratorCriterionStateResponse.cpp.o 
             CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenerato
             rCriterionVolumeAverage.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTes
             ter.dir/__/analyze/XMLGeneratorCriterionScalarFunction.cpp.o CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorCrit
             erionMassProperties.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.
             dir/__/analyze/XMLGeneratorCriterionLocalConstraint.cpp.o CMakeFil
             es/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorCriteri
             onSharpnessControl.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.d
             ir/__/analyze/XMLGeneratorCriterionPowerSurfaceDensity.cpp.o CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorCrit
             erionElasticEnergyPotential.cpp.o CMakeFiles/PlatoXMLGenerator_Uni
             tTester.dir/__/analyze/XMLGeneratorCriterionLocalOverhangAngleCont
             rol.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/X
             MLGeneratorCriterionGlobalOverhangAngleControl.cpp.o CMakeFiles/Pl
             atoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorCriterionThe
             rmoMechanicalCompliance.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTes
             ter.dir/__/analyze/XMLGeneratorCriterionTwoPhasePowerSurfaceDensit
             y.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XML
             GeneratorCriterionStressConstraintMassMinimization.cpp.o CMakeFile
             s/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorSupporte
             dMaterials.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/an
             alyze/XMLGeneratorFactoryMaterialModel.cpp.o CMakeFiles/PlatoXMLGe
             nerator_UnitTester.dir/__/analyze/XMLGeneratorMaterialBase.cpp.o C
             MakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenerator
             MaterialIsotropicThermal.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTe
             ster.dir/__/analyze/XMLGeneratorMaterialIsotropicElastic.cpp.o CMa
             keFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorMa
             terialOrthotropicElastic.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTe
             ster.dir/__/analyze/XMLGeneratorMaterialIsotropicElectrical.cpp.o 
             CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenerato
             rMaterialIsotropicHyperElastic.cpp.o CMakeFiles/PlatoXMLGenerator_
             UnitTester.dir/__/analyze/XMLGeneratorMaterialIsotropicThermoElast
             ic.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XM
             LGeneratorMaterialIsotropicElectroThermal.cpp.o CMakeFiles/PlatoXM
             LGenerator_UnitTester.dir/__/analyze/XMLGeneratorMaterialTwoPhaseI
             sotropicThermal.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/
             __/analyze/XMLGeneratorMaterialIsotropicThermoHyperElastic.cpp.o C
             MakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenerator
             MaterialTwoPhaseIsotropicElectrical.cpp.o CMakeFiles/PlatoXMLGener
             ator_UnitTester.dir/__/analyze/XMLGeneratorMaterialTwoPhaseIsotrop
             icElectroThermal.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir
             /__/analyze/XMLGeneratorSupportedProcedures.cpp.o CMakeFiles/Plato
             XMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorFactoryResidual
             .cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLG
             eneratorResidualBase.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester
             .dir/__/analyze/XMLGeneratorResidualMonolithic.cpp.o CMakeFiles/Pl
             atoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorResidualElec
             troThermal.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/an
             alyze/XMLGeneratorResidualLinearThermoMechanical.cpp.o CMakeFiles/
             PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorResidualNo
             nlinearThermoMechanical.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTes
             ter.dir/__/analyze/XMLGeneratorSupportedNeumannBoundaryConditions.
             cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGe
             neratorFactoryNeumannBCs.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTe
             ster.dir/__/analyze/XMLGeneratorNeumannScalarValued.cpp.o CMakeFil
             es/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorNeumann
             VectorValued.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/
             analyze/XMLGeneratorNeumannThermalRadiation.cpp.o CMakeFiles/Plato
             XMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorNeumannConvecti
             veThermalFlux.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__
             /analyze/XMLGeneratorNeumannInterfaceAnalyze.cpp.o CMakeFiles/Plat
             oXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorSupportedDiric
             hletBoundaryConditions.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTest
             er.dir/__/analyze/XMLGeneratorFactoryDirichletBCs.cpp.o CMakeFiles
             /PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorDirichlet
             Base.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/
             XMLGeneratorDirichletFixedValue.cpp.o CMakeFiles/PlatoXMLGenerator
             _UnitTester.dir/__/analyze/XMLGeneratorDirichletTimeFunction.cpp.o
              CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenerat
             orDirichletInterfaceAnalyze.cpp.o CMakeFiles/PlatoXMLGenerator_Uni
             tTester.dir/__/analyze/XMLGeneratorSupportedVolumeForces.cpp.o CMa
             keFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorFa
             ctoryVolumeForce.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir
             /__/analyze/XMLGeneratorVolumeForceBase.cpp.o CMakeFiles/PlatoXMLG
             enerator_UnitTester.dir/__/analyze/XMLGeneratorVolumeForceJouleHea
             ting.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/
             XMLGeneratorVolumeForceCurrentSource.cpp.o CMakeFiles/PlatoXMLGene
             rator_UnitTester.dir/__/analyze/XMLGeneratorVolumeForceTwoPhaseCur
             rentSource.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/an
             alyze/XMLGeneratorSupportedVolumeForceEvaluators.cpp.o CMakeFiles/
             PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorVolumeForc
             eEvaluatorBase.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/_
             _/analyze/XMLGeneratorVolumeForceEvaluatorAnalyze.cpp.o CMakeFiles
             /PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorVolumeFor
             ceEvaluatorBodyLoads.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester
             .dir/__/analyze/XMLGeneratorVolumeForceEvaluatorHeatSources.cpp.o 
             CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenerato
             rVolumeForceEvaluatorWeightedSum.cpp.o CMakeFiles/PlatoXMLGenerato
             r_UnitTester.dir/__/analyze/XMLGeneratorSupportedOutputQoIs.cpp.o 
             CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenerato
             rSimulatorBase.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/_
             _/analyze/XMLGeneratorSimulatorAnalyze.cpp.o CMakeFiles/PlatoXMLGe
             nerator_UnitTester.dir/__/analyze/XMLGeneratorFactorySolver.cpp.o 
             CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenerato
             rSolverBase.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/a
             nalyze/XMLGeneratorSolverNewtonRaphson.cpp.o CMakeFiles/PlatoXMLGe
             nerator_UnitTester.dir/__/analyze/XMLGeneratorConcentratedLoad.cpp
             .o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/parser/XMLGenera
             torMetaData.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/p
             arser/XMLGeneratorReadMetaData.cpp.o CMakeFiles/PlatoXMLGenerator_
             UnitTester.dir/__/parser/XMLGeneratorParsePrune.cpp.o CMakeFiles/P
             latoXMLGenerator_UnitTester.dir/__/parser/XMLGeneratorParseLimits.
             cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/parser/XMLGen
             eratorParseWriteVars.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester
             .dir/__/parser/XMLGeneratorParseVariables.cpp.o CMakeFiles/PlatoXM
             LGenerator_UnitTester.dir/__/parser/XMLGeneratorParseLinearSolver.
             cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/parser/XMLGen
             eratorParseNewtonRaphson.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTe
             ster.dir/__/solver/XMLGeneratorLinearEquationSolver.cpp.o CMakeFil
             es/PlatoXMLGenerator_UnitTester.dir/__/solver/XMLGeneratorSupporte
             dTpetraOptions.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/_
             _/solver/XMLGeneratorLinearEquationSolverAmgX.cpp.o CMakeFiles/Pla
             toXMLGenerator_UnitTester.dir/__/solver/XMLGeneratorLinearEquation
             SolverTacho.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/s
             olver/XMLGeneratorLinearEquationSolverTpetra.cpp.o CMakeFiles/Plat
             oXMLGenerator_UnitTester.dir/__/dakota/XMLGeneratorDakotaProblem.c
             pp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/dakota/XMLGene
             ratorDakotaUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester
             .dir/__/dakota/XMLGeneratorDakotaMethodBase.cpp.o CMakeFiles/Plato
             XMLGenerator_UnitTester.dir/__/dakota/XMLGeneratorDakotaMethodMDPS
             .cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/dakota/XMLGe
             neratorDakotaMethodMOGA.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTes
             ter.dir/__/dakota/XMLGeneratorDakotaMethodSBGO.cpp.o CMakeFiles/Pl
             atoXMLGenerator_UnitTester.dir/__/dakota/XMLGeneratorDakotaProcedu
             reBase.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/dakota
             /XMLGeneratorDakotaMethodSampling.cpp.o CMakeFiles/PlatoXMLGenerat
             or_UnitTester.dir/__/dakota/XMLGeneratorFactoryDakotaProcedure.cpp
             .o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/dakota/XMLGenera
             torDakotaProcedureSurrogateBasedGlobalOptimization.cpp.o CMakeFile
             s/PlatoXMLGenerator_UnitTester.dir/__/dakota/XMLGeneratorDakotaPro
             cedureDesignExperiments.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTes
             ter.dir/__/dakota/XMLGeneratorDakotaProcedureMultiDimParamStudy.cp
             p.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/dakota/XMLGener
             atorDakotaInterfaceFileUtilities.cpp.o CMakeFiles/PlatoXMLGenerato
             r_UnitTester.dir/__/dakota/XMLGeneratorDakotaDriverInputFileUtilit
             ies.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/utilities
             /XMLGeneratorDefaultOperationsUtilities.cpp.o CMakeFiles/PlatoXMLG
             enerator_UnitTester.dir/XMLGeneratorJasonCpp_UnitTester.cpp.o -o P
             latoXMLGenerator_UnitTester  -Wl,-rpath,/projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/ipopt-3.14.5-yqa
             3t7nymh2ylibygcz3hm55ork6hrvj/lib:/projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu24.04-cascadelake/gcc-13.3.0/googletest-1.15.2-f7rz
             o7g7ycz4k5run5qrhiwsyfvxxjjr/lib:/projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-1.86.0-fdvfbabo2n
             adzncflfpqnukfjvjxjxr7/lib:/projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gu
             rayd47ft2rgk6ooy7vs/lib:/projects/NT_Morph/spack/opt/spack/linux-u
             buntu24.04-cascadelake/gcc-13.3.0/zlib-1.3.1-gu4egx466spvhmcxmqr5f
             podishbjnta/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.
             04-cascadelake/gcc-13.3.0/cgns-4.4.0-2d4wdpzpnwazpb2romu3fhtsyyfbv
             cpj/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-casca
             delake/gcc-13.3.0/parmetis-4.0.3-okfaqfoxn3ndcfxnmfk3pmffrrxlilgy/
             lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadela
             ke/gcc-13.3.0/metis-5.1.0-p4c4srcqugzwppkdlazyv7u6xsh6gbdd/lib:/pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-
             13.3.0/parallel-netcdf-1.14.0-j7dxq4hxjay34o3raem6r6erdoo546t5/lib
             :/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/
             gcc-13.3.0/netcdf-c-4.9.2-zjcd6rbtdnnveof3xnqutugt5c77tlgc/lib:/pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-
             13.3.0/netlib-lapack-3.12.0-cwc6yfhgiulhyjgiqnegrdjk6aywfprw/lib:/
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-13.3.0/openblas-0.3.28-3r3ob7umzlgiggxo2iampego2a3da5bv/lib:/pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-1
             3.3.0/hwloc-2.11.1-c24vg2omsracl4e4cl2dy7fzlkniwue3/lib:::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::: /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.
             3.0/ipopt-3.14.5-yqa3t7nymh2ylibygcz3hm55ork6hrvj/lib/libipopt.so 
             ../../tools/libPlatoParser.a ../../tools/libPlatoExceptions.a ../.
             ./tools/libPlatoConsole.a ../../analyze/libPlatoAnalyze.a ../../da
             ta_layer/libPlatoDataLayer.a ../../Filters/libPlatoFilters.a ../..
             /interface/libPlatoInterface.a ../../models/libPlatoPenaltyModels.
             a ../../optimize/libPlatoOptimizer.a ../../proxy/libPlatoProxy.a .
             ./../PlatoSubproblemLibrary/Agent/libPlatoPSLAgent.a ../../PlatoSu
             bproblemLibraryInterface/libPlatoPlatoKernelLibraryInterface.a ../
             ../PlatoSubproblemLibrary/SpatialSearching/libPlatoPSLSpatialSearc
             hing.a ../../PlatoSubproblemLibrary/AbstractInterface/libPlatoPSLA
             bstractInterface.a ../../PlatoSubproblemLibrary/BoundedSupportFunc
             tion/libPlatoPSLBoundedSupportFunction.a ../../PlatoSubproblemLibr
             ary/DiscreteGlobalOptimization/libPlatoPSLDiscreteGlobalOptimizati
             on.a ../../PlatoSubproblemLibrary/Example/libPlatoPSLExample.a ../
             ../PlatoSubproblemLibrary/Filter/libPlatoPSLFilter.a ../../PlatoSu
             bproblemLibrary/Geometry/libPlatoPSLGeometry.a ../../PlatoSubprobl
             emLibrary/Helper/libPlatoPSLHelper.a ../../PlatoSubproblemLibrary/
             ParameterData/libPlatoPSLParameterData.a ../../tools/libPlatoParse
             r.a -L/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascade
             lake/gcc-13.3.0/jsoncpp-1.9.6-36gjw6thg32qa7a3byfqmzkcbp7qmy4x/lib
              -ljsoncpp /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-ca
             scadelake/gcc-13.3.0/googletest-1.15.2-f7rzo7g7ycz4k5run5qrhiwsyfv
             xxjjr/lib/libgtest.so.1.15.2 ../../Filters/libPlatoFilters.a ../..
             /data_layer/libPlatoDataLayer.a ../../tools/libPlatoParser.a ../..
             /tools/libPlatoExceptions.a ../../tools/libPlatoConsole.a /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.
             0/ipopt-3.14.5-yqa3t7nymh2ylibygcz3hm55ork6hrvj/lib/libipopt.so ..
             /../analyze/libPlatoAnalyze.a /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-1.86.0-fdvfbabo2nadz
             ncflfpqnukfjvjxjxr7/lib/libboost_serialization.so.1.86.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0
             /trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libmuelu-ada
             pters.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04
             -cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6
             ooy7vs/lib/libmuelu.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5g
             urayd47ft2rgk6ooy7vs/lib/libintrepid2.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-1
             5.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libifpack2.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-1
             3.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libames
             os2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6oo
             y7vs/lib/libml.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
             untu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd
             47ft2rgk6ooy7vs/lib/libgaleri-xpetra.so.15.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15
             .0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libgaleri-epetra.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/
             gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/li
             bifpack.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.
             04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rg
             k6ooy7vs/lib/libamesos.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtse
             c5gurayd47ft2rgk6ooy7vs/lib/libtrilinosss.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilin
             os-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libpercept.so.15.0 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/g
             cc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/lib
             intrepid.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24
             .04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2r
             gk6ooy7vs/lib/libstk_expreval.so.15.0 /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-md
             i5owtsec5gurayd47ft2rgk6ooy7vs/lib/libstk_emend.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/
             trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libstk_balanc
             e_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04
             -cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6
             ooy7vs/lib/libstk_tools_lib.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5
             owtsec5gurayd47ft2rgk6ooy7vs/lib/libstk_transfer_utils_lib.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/
             gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/li
             bstk_transfer.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd4
             7ft2rgk6ooy7vs/lib/libstk_io_util.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.
             0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libstk_io.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0
             /trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libstk_mesh_
             base.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-
             cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6o
             oy7vs/lib/libshards.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5g
             urayd47ft2rgk6ooy7vs/lib/libstk_search.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-
             15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libstk_math.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc
             -13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libst
             k_topology.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft
             2rgk6ooy7vs/lib/libzoltan2.so.15.0 /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5o
             wtsec5gurayd47ft2rgk6ooy7vs/lib/libstk_coupling.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/
             trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libstk_util_c
             ommand_line.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47f
             t2rgk6ooy7vs/lib/libstk_util_diag.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.
             0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libstk_util_registry.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake
             /gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/l
             ibstk_util_env.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
             untu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd
             47ft2rgk6ooy7vs/lib/libstk_util_parallel.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilino
             s-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libstk_util_util.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadel
             ake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/li
             b/libanasazitpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gu
             rayd47ft2rgk6ooy7vs/lib/libModeLaplace.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-
             15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libanasaziepetra.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelak
             e/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/
             libanasazi.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft
             2rgk6ooy7vs/lib/libbelosxpetra.so.15.0 /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-m
             di5owtsec5gurayd47ft2rgk6ooy7vs/lib/libbelostpetra.so.15.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3
             .0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libbelosep
             etra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-
             cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6o
             oy7vs/lib/libbelos.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gu
             rayd47ft2rgk6ooy7vs/lib/libaztecoo.so.15.0 /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0
             .0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libxpetra-sup.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-1
             3.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libxpet
             ra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-ca
             scadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy
             7vs/lib/libepetraext.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5
             gurayd47ft2rgk6ooy7vs/lib/libtriutils.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-1
             5.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libnemesis.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-1
             3.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libio_i
             nfo_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.
             04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rg
             k6ooy7vs/lib/libIonit.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec
             5gurayd47ft2rgk6ooy7vs/lib/libIotr.so.15.0 /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0
             .0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libIohb.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/
             trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libIogs.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelak
             e/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/
             libIotm.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.
             04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rg
             k6ooy7vs/lib/libIogn.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5
             gurayd47ft2rgk6ooy7vs/lib/libIovs.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.
             0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libIonull.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0
             /trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libIocgns.so
             .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascade
             lake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/l
             ib/libIopg.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft
             2rgk6ooy7vs/lib/libIoexnl.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5ow
             tsec5gurayd47ft2rgk6ooy7vs/lib/libIoex.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-
             15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libIoss.so.15.0 /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.
             3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libpamgen
             _extras.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.
             04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rg
             k6ooy7vs/lib/libpamgen.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtse
             c5gurayd47ft2rgk6ooy7vs/lib/libzoltan.so.15.0 -lm /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/zlib-1
             .3.1-gu4egx466spvhmcxmqr5fpodishbjnta/lib/libz.so /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/cgns-4
             .4.0-2d4wdpzpnwazpb2romu3fhtsyyfbvcpj/lib/libcgns.so /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/par
             metis-4.0.3-okfaqfoxn3ndcfxnmfk3pmffrrxlilgy/lib/libparmetis.so /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc
             -13.3.0/metis-5.1.0-p4c4srcqugzwppkdlazyv7u6xsh6gbdd/lib/libmetis.
             so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelak
             e/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/
             libaprepro_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
             untu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd
             47ft2rgk6ooy7vs/lib/libmapvarlib.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0
             -mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libsuplib.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/
             trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libsupes.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadela
             ke/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib
             /libexodus_for.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
             untu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd
             47ft2rgk6ooy7vs/lib/libsuplib_cpp.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.
             0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libsuplib_c.so.15.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3
             .0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libchaco.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascad
             elake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/
             lib/libexoIIv2for32.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5g
             urayd47ft2rgk6ooy7vs/lib/libexodus.so.15.0 /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/parallel-netc
             df-1.14.0-j7dxq4hxjay34o3raem6r6erdoo546t5/lib/libpnetcdf.so /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13
             .3.0/netcdf-c-4.9.2-zjcd6rbtdnnveof3xnqutugt5c77tlgc/lib/libnetcdf
             .so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadela
             ke/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib
             /libtacho.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             4.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2
             rgk6ooy7vs/lib/libtpetraext.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5
             owtsec5gurayd47ft2rgk6ooy7vs/lib/libtpetrainout.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/
             trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libtpetra.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadel
             ake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/li
             b/libtpetraclassic.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gu
             rayd47ft2rgk6ooy7vs/lib/libkokkostsqr.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-1
             5.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libepetra.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13
             .3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libminit
             ensor.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04
             -cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6
             ooy7vs/lib/libsacado.so.15.0 /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5
             gurayd47ft2rgk6ooy7vs/lib/libteuchoskokkoscomm.so.15.0 /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/t
             rilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libteuchoskokk
             oscompat.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24
             .04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2r
             gk6ooy7vs/lib/libteuchosnumerics.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0
             -mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libteuchoscomm.so.15.0 /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13
             .3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libteuch
             osparameterlist.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5guray
             d47ft2rgk6ooy7vs/lib/libteuchosparser.so.15.0 /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-1
             5.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libkokkoskernels.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake
             /gcc-13.3.0/netlib-lapack-3.12.0-cwc6yfhgiulhyjgiqnegrdjk6aywfprw/
             lib/liblapack.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24
             .04-cascadelake/gcc-13.3.0/openblas-0.3.28-3r3ob7umzlgiggxo2iampeg
             o2a3da5bv/lib/libopenblas.so /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu24.04-cascadelake/gcc-13.3.0/metis-5.1.0-p4c4srcqugzwppk
             dlazyv7u6xsh6gbdd/lib/libmetis.so /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5ow
             tsec5gurayd47ft2rgk6ooy7vs/lib/libteuchosremainder.so.15.0 /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3
             .0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libteuchos
             core.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-
             cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6o
             oy7vs/lib/libkokkossimd.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu24.04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owts
             ec5gurayd47ft2rgk6ooy7vs/lib/libkokkosalgorithms.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0
             /trilinos-15.0.0-mdi5owtsec5gurayd47ft2rgk6ooy7vs/lib/libkokkoscon
             tainers.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.
             04-cascadelake/gcc-13.3.0/trilinos-15.0.0-mdi5owtsec5gurayd47ft2rg
             k6ooy7vs/lib/libkokkoscore.so.15.0 /usr/lib/x86_64-linux-gnu/libdl
             .a /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelak
             e/gcc-13.3.0/hwloc-2.11.1-c24vg2omsracl4e4cl2dy7fzlkniwue3/lib/lib
             hwloc.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-casc
             adelake/gcc-13.3.0/boost-1.86.0-fdvfbabo2nadzncflfpqnukfjvjxjxr7/l
             ib/libboost_stacktrace_from_exception-mt.so /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-1.86.0
             -fdvfbabo2nadzncflfpqnukfjvjxjxr7/lib/libboost_stacktrace_from_exc
             eption.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cas
             cadelake/gcc-13.3.0/boost-1.86.0-fdvfbabo2nadzncflfpqnukfjvjxjxr7/
             lib/libboost_filesystem-mt.so /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-1.86.0-fdvfbabo2nadz
             ncflfpqnukfjvjxjxr7/lib/libboost_filesystem.so /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-1.8
             6.0-fdvfbabo2nadzncflfpqnukfjvjxjxr7/lib/libboost_graph-mt.so /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-1
             3.3.0/boost-1.86.0-fdvfbabo2nadzncflfpqnukfjvjxjxr7/lib/libboost_g
             raph.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-casca
             delake/gcc-13.3.0/boost-1.86.0-fdvfbabo2nadzncflfpqnukfjvjxjxr7/li
             b/libboost_program_options-mt.so /projects/NT_Morph/spack/opt/spac
             k/linux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-1.86.0-fdvfbabo2n
             adzncflfpqnukfjvjxjxr7/lib/libboost_program_options.so /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/b
             oost-1.86.0-fdvfbabo2nadzncflfpqnukfjvjxjxr7/lib/libboost_regex-mt
             .so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadela
             ke/gcc-13.3.0/boost-1.86.0-fdvfbabo2nadzncflfpqnukfjvjxjxr7/lib/li
             bboost_regex.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.
             04-cascadelake/gcc-13.3.0/boost-1.86.0-fdvfbabo2nadzncflfpqnukfjvj
             xjxr7/lib/libboost_serialization-mt.so /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-1.86.0-fdvf
             babo2nadzncflfpqnukfjvjxjxr7/lib/libboost_serialization.so /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3
             .0/boost-1.86.0-fdvfbabo2nadzncflfpqnukfjvjxjxr7/lib/libboost_wser
             ialization-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24
             .04-cascadelake/gcc-13.3.0/boost-1.86.0-fdvfbabo2nadzncflfpqnukfjv
             jxjxr7/lib/libboost_wserialization.so /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-1.86.0-fdvfb
             abo2nadzncflfpqnukfjvjxjxr7/lib/libboost_stacktrace_addr2line-mt.s
             o /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake
             /gcc-13.3.0/boost-1.86.0-fdvfbabo2nadzncflfpqnukfjvjxjxr7/lib/libb
             oost_stacktrace_addr2line.so /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-1.86.0-fdvfbabo2nadzn
             cflfpqnukfjvjxjxr7/lib/libboost_stacktrace_backtrace-mt.so /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3
             .0/boost-1.86.0-fdvfbabo2nadzncflfpqnukfjvjxjxr7/lib/libboost_stac
             ktrace_backtrace.so /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u24.04-cascadelake/gcc-13.3.0/boost-1.86.0-fdvfbabo2nadzncflfpqnuk
             fjvjxjxr7/lib/libboost_stacktrace_basic-mt.so /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-1.86
             .0-fdvfbabo2nadzncflfpqnukfjvjxjxr7/lib/libboost_stacktrace_basic.
             so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelak
             e/gcc-13.3.0/boost-1.86.0-fdvfbabo2nadzncflfpqnukfjvjxjxr7/lib/lib
             boost_stacktrace_noop-mt.so /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-1.86.0-fdvfbabo2nadznc
             flfpqnukfjvjxjxr7/lib/libboost_stacktrace_noop.so /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-13.3.0/boost-
             1.86.0-fdvfbabo2nadzncflfpqnukfjvjxjxr7/lib/libboost_system-mt.so 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/g
             cc-13.3.0/boost-1.86.0-fdvfbabo2nadzncflfpqnukfjvjxjxr7/lib/libboo
             st_system.so
     6487    make[2]: Leaving directory '/projects/NT_Morph/engine/build'
     6488    [ 91%] Built target PlatoXMLGenerator_UnitTester
     6489    make[1]: Leaving directory '/projects/NT_Morph/engine/build'
  >> 6490    make: *** [Makefile:149: all] Error 2

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-platoengine-develop-l35nke2djzgkl2fx2gsn2stobyyojfro/spack-build-out.txt

==> Warning: Skipping build of morphormtests-main-rh3d3mlgxcdg7bcytmmxyjhlwmyblmeg since platoengine-develop-l35nke2djzgkl2fx2gsn2stobyyojfro failed
==> Warning: Skipping build of platoanalyze-develop-qtzjptwkxvdn35miruamhvs4y6tcgnq4 since platoengine-develop-l35nke2djzgkl2fx2gsn2stobyyojfro failed
==> Error: morphormtests-main-rh3d3mlgxcdg7bcytmmxyjhlwmyblmeg: Package was not installed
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
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.04 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    0.57 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.05 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.01 sec
    Start 5: PlatoMainUnitTester
Could not find executable /projects/NT_Morph/engine/build/apps/services/unittest/PlatoMainUnitTester
Looked in the following places:
/projects/NT_Morph/engine/build/apps/services/unittest/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/Release/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/Release/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/Debug/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/Debug/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/MinSizeRel/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/MinSizeRel/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/RelWithDebInfo/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/RelWithDebInfo/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/Deployment/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/Deployment/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/Development/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/Development/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/Release/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/Release/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/Debug/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/Debug/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/MinSizeRel/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/MinSizeRel/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/RelWithDebInfo/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/RelWithDebInfo/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/Deployment/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/Deployment/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/Development/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/Development/PlatoMainUnitTester
Unable to find executable: /projects/NT_Morph/engine/build/apps/services/unittest/PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............***Not Run   0.00 sec

80% tests passed, 1 tests failed out of 5

Label Time Summary:
large    =   0.00 sec*proc (1 test)
small    =   0.66 sec*proc (4 tests)

Total Test time (real) =   0.67 sec

The following tests FAILED:
	  5 - PlatoMainUnitTester (Not Run)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/engine/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
+ '[' 8 -ne 0 ']'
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
+ rm -rf build build-linux-ubuntu24.04-cascadelake-l35nke2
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
 -   owiffgv  morphormtests@main%gcc@11.4.0+analyze_tests+cuda+esp+hex~ipo+mpi+prune+stk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/morphormtests generator=make arch=linux-ubuntu24.04-cascadelake
 -   t3chhei      ^cmake@3.31.2%gcc@11.4.0~doc+ncurses+ownlibs~qtgui build_system=generic build_type=RelWithDebInfo arch=linux-ubuntu24.04-cascadelake
 -   3p4ta2z          ^curl@8.11.1%gcc@11.4.0~gssapi~ldap~libidn2~librtmp~libssh~libssh2+nghttp2 build_system=autotools libs=shared,static tls=openssl arch=linux-ubuntu24.04-cascadelake
 -   llf77qn              ^nghttp2@1.64.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   tcbdtvc                  ^diffutils@3.10%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   3wa6iqz              ^openssl@3.4.0%gcc@11.4.0~docs+shared build_system=generic certs=mozilla arch=linux-ubuntu24.04-cascadelake
 -   6uksmti                  ^ca-certificates-mozilla@2023-05-30%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   mnnkm5i          ^ncurses@6.5%gcc@11.4.0~symlinks+termlib abi=none build_system=autotools patches=7a351bc arch=linux-ubuntu24.04-cascadelake
 -   fee66bp          ^zlib-ng@2.2.3%gcc@11.4.0+compat~new_strategies+opt+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   uiawpsk      ^cuda@11.6.2%gcc@11.4.0~allow-unsupported-compilers~dev build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   rvtke7y          ^libxml2@2.13.5%gcc@11.4.0~http+pic~python+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   wiw23t3              ^libiconv@1.17%gcc@11.4.0 build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   npt5525              ^xz@5.4.6%gcc@11.4.0~pic build_system=autotools libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   if72u3m      ^esp@121Lin%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   dywhtfj          ^python@3.11.7%gcc@11.4.0+bz2+crypt+ctypes+dbm~debug+libxml2+lzma~optimizations+pic+pyexpat+pythoncmd+readline+shared+sqlite3+ssl~tkinter+uuid+zlib build_system=generic patches=13fa8bf,b0615b2,ebdca64,f2fd060 arch=linux-ubuntu24.04-cascadelake
 -   okkd53l              ^bzip2@1.0.8%gcc@11.4.0~debug~pic+shared build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   yh47db5              ^expat@2.6.4%gcc@11.4.0+libbsd build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   6lzvt5i                  ^libbsd@0.12.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   rnbimj2                      ^libmd@1.0.4%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   myq2kj7              ^gdbm@1.23%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   iibwvqp              ^gettext@0.23.1%gcc@11.4.0+bzip2+curses+git~libunistring+libxml2+pic+shared+tar+xz build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   f4woecs                  ^tar@1.35%gcc@11.4.0 build_system=autotools zip=pigz arch=linux-ubuntu24.04-cascadelake
 -   cwctv5e                      ^pigz@2.8%gcc@11.4.0 build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   rvle77j              ^libffi@3.4.6%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   63v44vw              ^libxcrypt@4.4.35%gcc@11.4.0~obsolete_api build_system=autotools patches=4885da3 arch=linux-ubuntu24.04-cascadelake
 -   ikgen2o              ^readline@8.2%gcc@11.4.0 build_system=autotools patches=1ea4349,24f587b,3d9885e,5911a5b,622ba38,6c8adf8,758e2ec,79572ee,a177edc,bbf97f1,c7b45ff,e0013d9,e065038 arch=linux-ubuntu24.04-cascadelake
 -   lgth4xk              ^sqlite@3.46.0%gcc@11.4.0+column_metadata+dynamic_extensions+fts~functions+rtree build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   iqusx67              ^util-linux-uuid@2.40.2%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   5uz7uoj      ^gcc-runtime@11.4.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
[e]  tjzktbr      ^glibc@2.39%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   jmtjg7v      ^gmake@4.4.1%gcc@11.4.0~guile build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   n6joqij      ^hdf5@1.12.2%gcc@11.4.0~cxx~fortran+hl~ipo~java+mpi+shared~szip~threadsafe+tools api=default build_system=cmake build_type=RelWithDebInfo generator=make patches=f42732a arch=linux-ubuntu24.04-cascadelake
 -   hiad6hx          ^openmpi@5.0.6%gcc@11.4.0+atomics~cuda~debug~gpfs~internal-hwloc~internal-libevent~internal-pmix~java~lustre~memchecker~openshmem~romio+rsh~static~two_level_namespace+vt+wrapper-rpath build_system=autotools fabrics=none romio-filesystem=none schedulers=none arch=linux-ubuntu24.04-cascadelake
 -   2if77co              ^autoconf@2.72%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   tt2tbil                  ^m4@1.4.19%gcc@11.4.0+sigsegv build_system=autotools patches=9dc5fbd,bfdffa7 arch=linux-ubuntu24.04-cascadelake
 -   vgpsiy2                      ^libsigsegv@2.14%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   kthkvnl              ^automake@1.16.5%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   6p462t5              ^hwloc@2.11.1%gcc@11.4.0~cairo+cuda~gl~level_zero~libudev+libxml2~nvml~opencl+pci~rocm build_system=autotools cuda_arch=86 libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   t5s2afa                  ^libpciaccess@0.17%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   cslxk3x                      ^util-macros@1.20.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   qvh47uw              ^libevent@2.1.12%gcc@11.4.0+openssl build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   3lm3gce              ^libtool@2.4.7%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   t6rlj6p                  ^findutils@4.10.0%gcc@11.4.0 build_system=autotools patches=440b954 arch=linux-ubuntu24.04-cascadelake
 -   bcsz6eh              ^numactl@2.0.18%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   er3acfz              ^openssh@9.9p1%gcc@11.4.0+gssapi build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   lkeajph                  ^krb5@1.21.3%gcc@11.4.0+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   akwole7                      ^bison@3.8.2%gcc@11.4.0~color build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   cmvzezq                  ^libedit@3.1-20240808%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   ubtfiz7              ^perl@5.40.0%gcc@11.4.0+cpanm+opcode+open+shared+threads build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   zvomhrs                  ^berkeley-db@18.1.40%gcc@11.4.0+cxx~docs+stl build_system=autotools patches=26090f4,b231fcc arch=linux-ubuntu24.04-cascadelake
 -   ezowhgy              ^pmix@5.0.5%gcc@11.4.0~munge~python build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   55ygkz4          ^pkgconf@2.3.0%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   nkhc46w      ^numdiff@5.9.0%gcc@11.4.0~gmp~nls build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   td7mtyn      ^platoanalyze@develop%gcc@11.4.0+amgx+cuda~debug+enginemesh+epetra+esp+geometry+helmholtz+hex~ipo+meshmap+mpmd~omega-h~openmp+parallel+physics+python~rocket+tacho+tpetra+unittests~verificationdoc+verificationtests~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/analyze generator=make arch=linux-ubuntu24.04-cascadelake
 -   oa6vjr6          ^amgx@2.3.0%gcc@11.4.0+cuda~ipo~magma~mkl+mpi build_system=cmake build_type=RelWithDebInfo cuda_arch=86 generator=make arch=linux-ubuntu24.04-cascadelake
 -   p5ldijw          ^arborx@v1.1%gcc@11.4.0~cuda~ipo~mpi~openmp~serial build_system=cmake build_type=RelWithDebInfo generator=make patches=7e2311f arch=linux-ubuntu24.04-cascadelake
 -   lcamqvz          ^netlib-lapack@3.12.0%gcc@11.4.0~external-blas~ipo+lapacke+pic+shared~xblas build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   cn2atgp          ^trilinos@15.0.0%gcc@11.4.0~adelus~adios2+amesos+amesos2+anasazi+aztec~basker+belos+boost+chaco~complex+cuda~cuda_rdc~debug~dtk+epetra+epetraext~epetraextbtf~epetraextexperimental~epetraextgraphreorderings+exodus+explicit_template_instantiation~float+fortran~gtest~hdf5~hypre+ifpack+ifpack2+intrepid+intrepid2~ipo~isorropia+kokkos+kokkoskernels~mesquite+minitensor+ml+mpi+muelu~mumps~nox~openmp+pamgen~panzer+percept~phalanx~piro~python~rocm~rocm_rdc~rol~rythmos+sacado~scorec+shards+shared~shylu+stk~stokhos~stratimikos~strumpack~suite-sparse~superlu~superlu-dist+tacho~teko~tempus+teuchos~thyra+tpetra~trilinoscouplings~uvm+wrapper~x11+zoltan+zoltan2 build_system=cmake build_type=RelWithDebInfo cuda_arch=86 cxxstd=17 generator=make gotype=int arch=linux-ubuntu24.04-cascadelake
 -   6r4qj5z              ^cgns@4.4.0%gcc@11.4.0~base_scope~fortran+hdf5~int64~ipo~legacy~mem_debug+mpi~pic+scoping+shared~static~testing~tools build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   kead26j              ^kokkos-nvcc-wrapper@4.4.01%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   k52urj4              ^matio@1.5.26%gcc@11.4.0+hdf5+shared+zlib build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   7i6j6au              ^metis@5.1.0%gcc@11.4.0~gdb~int64~ipo~no_warning~real64+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4991da9,93a7903,b1225da arch=linux-ubuntu24.04-cascadelake
 -   e5fgq6b              ^netcdf-c@4.9.2%gcc@11.4.0+blosc~byterange~dap~fsync~hdf4~jna~logging+mpi~nczarr_zip+optimize+parallel-netcdf+pic+shared+szip+zstd build_system=autotools patches=0161eb8 arch=linux-ubuntu24.04-cascadelake
 -   r2ydwom                  ^c-blosc@1.21.5%gcc@11.4.0+avx2~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   ebv55ce                      ^lz4@1.10.0%gcc@11.4.0+pic build_system=makefile libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   5ndkaq5                      ^snappy@1.2.1%gcc@11.4.0~ipo+pic+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   e5lvqcq                  ^libaec@1.0.6%gcc@11.4.0~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   j3jsdw4                  ^zstd@1.5.6%gcc@11.4.0+programs build_system=makefile compression=none libs=shared,static arch=linux-ubuntu24.04-cascadelake
 -   rzrngv3              ^openblas@0.3.28%gcc@11.4.0~bignuma~consistent_fpcsr+dynamic_dispatch+fortran~ilp64+locking+pic+shared build_system=makefile patches=d0b9276 symbol_suffix=none threads=none arch=linux-ubuntu24.04-cascadelake
 -   or677zq              ^parallel-netcdf@1.14.0%gcc@11.4.0~burstbuffer+cxx~examples+fortran+pic+shared build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   dl7qtix              ^parmetis@4.0.3%gcc@11.4.0~gdb~int64~ipo+shared build_system=cmake build_type=RelWithDebInfo generator=make patches=4f89253,50ed208,704b84f arch=linux-ubuntu24.04-cascadelake
 -   7a4jd4k              ^zlib@1.3.1%gcc@11.4.0+optimize+pic+shared build_system=makefile arch=linux-ubuntu24.04-cascadelake
 -   nuszvid      ^platoengine@develop%gcc@11.4.0~albany_tests+analyze_tests+cuda~dakota~debug+esp+expy+geometry~ipo+ipopt+jsoncpp+platomain+platoproxy+platostatics+prune~rol~services+stk~tpetra_tests+unit_testing~xtk build_system=cmake build_type=RelWithDebInfo cuda_arch=86 dev_path=/projects/NT_Morph/engine generator=make arch=linux-ubuntu24.04-cascadelake
 -   ydrgrzx          ^boost@1.86.0%gcc@11.4.0~atomic~charconv~chrono~clanglibcpp~cobalt~container~context~contract~coroutine~date_time~debug+exception~fiber+filesystem+graph~graph_parallel~icu~iostreams~json~locale~log+math~mpi+multithreaded~nowide~numpy~pic+program_options~python~random+regex+serialization+shared~signals~singlethreaded+stacktrace+system~taggedlayout~test~thread~timer~type_erasure~url~versionedlayout~wave build_system=generic cxxstd=11 patches=a440f96 visibility=hidden arch=linux-ubuntu24.04-cascadelake
 -   kla5xxe          ^googletest@1.15.2%gcc@11.4.0~absl+gmock~ipo+pthreads+shared build_system=cmake build_type=RelWithDebInfo cxxstd=14 generator=make arch=linux-ubuntu24.04-cascadelake
 -   n2elef7          ^ipopt@3.14.5%gcc@11.4.0+Tpmumps~coinhsl~debug~metis~mumps build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   w74o3ku              ^Tpmumps@3.0.4%gcc@11.4.0+metis build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   gwn5iwc          ^jsoncpp@1.9.6%gcc@11.4.0~ipo build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   nrzhyey          ^nlopt@2.9.1%gcc@11.4.0~cxx~guile~ipo~matlab~octave+python+shared build_system=cmake build_type=RelWithDebInfo generator=make arch=linux-ubuntu24.04-cascadelake
 -   bhm43xq              ^python-venv@1.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   q2qukjn              ^swig@4.1.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   mzvb45h                  ^pcre2@10.44%gcc@11.4.0~jit+multibyte+pic build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   putipw5          ^py-numpy@2.2.0%gcc@11.4.0 build_system=python_pip patches=873745d arch=linux-ubuntu24.04-cascadelake
 -   q2p6sli              ^py-cython@3.0.11%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   cu7l6ga                  ^py-setuptools@69.2.0%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   q3qeba5              ^py-meson-python@0.16.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   poqclit                  ^meson@1.5.1%gcc@11.4.0 build_system=python_pip patches=0f0b1bd arch=linux-ubuntu24.04-cascadelake
 -   lbexbjb                      ^ninja@1.12.1%gcc@11.4.0+re2c build_system=generic patches=93f4bb3 arch=linux-ubuntu24.04-cascadelake
 -   znu2v3y                          ^re2c@3.1%gcc@11.4.0 build_system=autotools arch=linux-ubuntu24.04-cascadelake
 -   qvuzk3g                  ^py-packaging@24.2%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   qzykykh                      ^py-flit-core@3.9.0%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   3jdeq7l                  ^py-pyproject-metadata@0.7.1%gcc@11.4.0 build_system=python_pip arch=linux-ubuntu24.04-cascadelake
 -   jzrtudv              ^py-pip@24.3.1%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake
 -   3qwwio5              ^py-wheel@0.41.2%gcc@11.4.0 build_system=generic arch=linux-ubuntu24.04-cascadelake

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
==> Installing ca-certificates-mozilla-2023-05-30-6uksmtildlszzuac64n6jydr3qtxucvo [3/94]
==> No binary for ca-certificates-mozilla-2023-05-30-6uksmtildlszzuac64n6jydr3qtxucvo found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5f/5fadcae90aa4ae041150f8e2d26c37d980522cdb49f923fc1e1b5eb8d74e71ad
==> No patches needed for ca-certificates-mozilla
==> ca-certificates-mozilla: Executing phase: 'install'
==> ca-certificates-mozilla: Successfully installed ca-certificates-mozilla-2023-05-30-6uksmtildlszzuac64n6jydr3qtxucvo
  Stage: 0.00s.  Install: 0.00s.  Post-install: 0.00s.  Total: 0.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ca-certificates-mozilla-2023-05-30-6uksmtildlszzuac64n6jydr3qtxucvo
==> Installing boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64 [4/94]
==> No binary for boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/1b/1bed88e40401b2cb7a1f76d4bab499e352fa4d0c5f31c0dbae64e24d34d7513b.tar.bz2
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/boost/bootstrap-compiler.patch
==> Ran patch() for boost
==> boost: Executing phase: 'install'
==> boost: Successfully installed boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64
  Stage: 14.65s.  Install: 59.40s.  Post-install: 2.14s.  Total: 1m 16.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64
==> Installing gmake-4.4.1-jmtjg7vbcut232i573dsiaz4jq3beyuz [5/94]
==> No binary for gmake-4.4.1-jmtjg7vbcut232i573dsiaz4jq3beyuz found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/dd/dd16fb1d67bfab79a72f5e8390735c49e3e8e70b4945a15ab1f81ddb78658fb3.tar.gz
==> No patches needed for gmake
==> gmake: Executing phase: 'install'
==> gmake: Successfully installed gmake-4.4.1-jmtjg7vbcut232i573dsiaz4jq3beyuz
  Stage: 0.05s.  Install: 8.40s.  Post-install: 0.01s.  Total: 8.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gmake-4.4.1-jmtjg7vbcut232i573dsiaz4jq3beyuz
==> Installing libffi-3.4.6-rvle77j6lclfxdwmzzj4wb47qecsd7hk [6/94]
==> No binary for libffi-3.4.6-rvle77j6lclfxdwmzzj4wb47qecsd7hk found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b0/b0dea9df23c863a7a50e825440f3ebffabd65df1497108e5d437747843895a4e.tar.gz
==> No patches needed for libffi
==> libffi: Executing phase: 'autoreconf'
==> libffi: Executing phase: 'configure'
==> libffi: Executing phase: 'build'
==> libffi: Executing phase: 'install'
==> libffi: Successfully installed libffi-3.4.6-rvle77j6lclfxdwmzzj4wb47qecsd7hk
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 2.53s.  Build: 0.88s.  Install: 0.15s.  Post-install: 0.01s.  Total: 3.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libffi-3.4.6-rvle77j6lclfxdwmzzj4wb47qecsd7hk
==> Installing numdiff-5.9.0-nkhc46wixgii3w5sycindxqbndcs2cjw [7/94]
==> No binary for numdiff-5.9.0-nkhc46wixgii3w5sycindxqbndcs2cjw found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/87/87284a117944723eebbf077f857a0a114d818f8b5b54d289d59e73581194f5ef.tar.gz
==> No patches needed for numdiff
==> numdiff: Executing phase: 'autoreconf'
==> numdiff: Executing phase: 'configure'
==> numdiff: Executing phase: 'build'
==> numdiff: Executing phase: 'install'
==> numdiff: Successfully installed numdiff-5.9.0-nkhc46wixgii3w5sycindxqbndcs2cjw
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 2.39s.  Build: 0.13s.  Install: 0.26s.  Post-install: 0.01s.  Total: 2.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/numdiff-5.9.0-nkhc46wixgii3w5sycindxqbndcs2cjw
==> Installing zstd-1.5.6-j3jsdw4cegr3665kb2lyf7xnhd7izihl [8/94]
==> No binary for zstd-1.5.6-j3jsdw4cegr3665kb2lyf7xnhd7izihl found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/30/30f35f71c1203369dc979ecde0400ffea93c27391bfd2ac5a9715d2173d92ff7.tar.gz
==> No patches needed for zstd
==> zstd: Executing phase: 'edit'
==> zstd: Executing phase: 'build'
==> zstd: Executing phase: 'install'
==> zstd: Successfully installed zstd-1.5.6-j3jsdw4cegr3665kb2lyf7xnhd7izihl
  Stage: 0.05s.  Edit: 0.00s.  Build: 0.00s.  Install: 12.09s.  Post-install: 0.01s.  Total: 12.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zstd-1.5.6-j3jsdw4cegr3665kb2lyf7xnhd7izihl
==> Installing libmd-1.0.4-rnbimj2xsf57phj5gy5i2kiera6taiou [9/94]
==> No binary for libmd-1.0.4-rnbimj2xsf57phj5gy5i2kiera6taiou found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f5/f51c921042e34beddeded4b75557656559cf5b1f2448033b4c1eec11c07e530f.tar.xz
==> No patches needed for libmd
==> libmd: Executing phase: 'autoreconf'
==> libmd: Executing phase: 'configure'
==> libmd: Executing phase: 'build'
==> libmd: Executing phase: 'install'
==> libmd: Successfully installed libmd-1.0.4-rnbimj2xsf57phj5gy5i2kiera6taiou
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 2.00s.  Build: 0.49s.  Install: 0.12s.  Post-install: 0.01s.  Total: 2.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libmd-1.0.4-rnbimj2xsf57phj5gy5i2kiera6taiou
==> Installing zlib-1.3.1-7a4jd4kjfb4ibj2jxkif5q4bhu7unejy [10/94]
==> No binary for zlib-1.3.1-7a4jd4kjfb4ibj2jxkif5q4bhu7unejy found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9a/9a93b2b7dfdac77ceba5a558a580e74667dd6fede4585b91eefb60f03b72df23.tar.gz
==> No patches needed for zlib
==> zlib: Executing phase: 'edit'
==> zlib: Executing phase: 'build'
==> zlib: Executing phase: 'install'
==> zlib: Successfully installed zlib-1.3.1-7a4jd4kjfb4ibj2jxkif5q4bhu7unejy
  Stage: 0.03s.  Edit: 0.24s.  Build: 0.44s.  Install: 0.09s.  Post-install: 0.01s.  Total: 0.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1.3.1-7a4jd4kjfb4ibj2jxkif5q4bhu7unejy
==> Installing libiconv-1.17-wiw23t3lldjzey5kg5nkzltpzsyshxyr [11/94]
==> No binary for libiconv-1.17-wiw23t3lldjzey5kg5nkzltpzsyshxyr found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8f/8f74213b56238c85a50a5329f77e06198771e70dd9a739779f4c02f65d971313.tar.gz
==> No patches needed for libiconv
==> libiconv: Executing phase: 'autoreconf'
==> libiconv: Executing phase: 'configure'
==> libiconv: Executing phase: 'build'
==> libiconv: Executing phase: 'install'
==> libiconv: Successfully installed libiconv-1.17-wiw23t3lldjzey5kg5nkzltpzsyshxyr
  Stage: 0.11s.  Autoreconf: 0.00s.  Configure: 7.72s.  Build: 6.62s.  Install: 0.38s.  Post-install: 0.03s.  Total: 14.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libiconv-1.17-wiw23t3lldjzey5kg5nkzltpzsyshxyr
==> Installing pcre2-10.44-mzvb45hdhjjwljeqmaocjk2v6r2kerzq [12/94]
==> No binary for pcre2-10.44-mzvb45hdhjjwljeqmaocjk2v6r2kerzq found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/d3/d34f02e113cf7193a1ebf2770d3ac527088d485d4e047ed10e5d217c6ef5de96.tar.bz2
==> No patches needed for pcre2
==> pcre2: Executing phase: 'autoreconf'
==> pcre2: Executing phase: 'configure'
==> pcre2: Executing phase: 'build'
==> pcre2: Executing phase: 'install'
==> pcre2: Successfully installed pcre2-10.44-mzvb45hdhjjwljeqmaocjk2v6r2kerzq
  Stage: 0.24s.  Autoreconf: 0.00s.  Configure: 2.21s.  Build: 11.22s.  Install: 0.37s.  Post-install: 0.04s.  Total: 14.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pcre2-10.44-mzvb45hdhjjwljeqmaocjk2v6r2kerzq
==> Installing lz4-1.10.0-ebv55ce24as2bo7i24u4qwx35vkuh3vy [13/94]
==> No binary for lz4-1.10.0-ebv55ce24as2bo7i24u4qwx35vkuh3vy found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/53/537512904744b35e232912055ccf8ec66d768639ff3abe5788d90d792ec5f48b.tar.gz
==> Ran patch() for lz4
==> lz4: Executing phase: 'edit'
==> lz4: Executing phase: 'build'
==> lz4: Executing phase: 'install'
==> lz4: Successfully installed lz4-1.10.0-ebv55ce24as2bo7i24u4qwx35vkuh3vy
  Stage: 0.02s.  Edit: 0.00s.  Build: 5.79s.  Install: 0.06s.  Post-install: 0.01s.  Total: 5.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/lz4-1.10.0-ebv55ce24as2bo7i24u4qwx35vkuh3vy
==> Installing util-macros-1.20.1-cslxk3xwk3mha2zyjcuxqlmlf3q6unpp [14/94]
==> No binary for util-macros-1.20.1-cslxk3xwk3mha2zyjcuxqlmlf3q6unpp found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0b/0b308f62dce78ac0f4d9de6888234bf170f276b64ac7c96e99779bb4319bcef5.tar.xz
==> No patches needed for util-macros
==> util-macros: Executing phase: 'autoreconf'
==> util-macros: Executing phase: 'configure'
==> util-macros: Executing phase: 'build'
==> util-macros: Executing phase: 'install'
==> util-macros: Successfully installed util-macros-1.20.1-cslxk3xwk3mha2zyjcuxqlmlf3q6unpp
  Stage: 0.01s.  Autoreconf: 0.00s.  Configure: 1.16s.  Build: 0.00s.  Install: 0.01s.  Post-install: 0.01s.  Total: 1.22s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/util-macros-1.20.1-cslxk3xwk3mha2zyjcuxqlmlf3q6unpp
==> Installing openblas-0.3.28-rzrngv3xo34q3bwyn574sunnrcdvsmpa [15/94]
==> No binary for openblas-0.3.28-rzrngv3xo34q3bwyn574sunnrcdvsmpa found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f1/f1003466ad074e9b0c8d421a204121100b0751c96fc6fcf3d1456bd12f8a00a1.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/openblas/openblas-0.3.28-thread-buffer.patch
==> openblas: Executing phase: 'edit'
==> openblas: Executing phase: 'build'
==> openblas: Executing phase: 'install'
==> openblas: Successfully installed openblas-0.3.28-rzrngv3xo34q3bwyn574sunnrcdvsmpa
  Stage: 0.72s.  Edit: 0.00s.  Build: 2m 57.00s.  Install: 1.31s.  Post-install: 0.09s.  Total: 2m 59.14s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openblas-0.3.28-rzrngv3xo34q3bwyn574sunnrcdvsmpa
==> Installing berkeley-db-18.1.40-zvomhrsz6eq2eheahcltf5geqg4qvgy4 [16/94]
==> No binary for berkeley-db-18.1.40-zvomhrsz6eq2eheahcltf5geqg4qvgy4 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0c/0cecb2ef0c67b166de93732769abdeba0555086d51de1090df325e18ee8da9c8.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/drop-docs.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/berkeley-db/tls.patch
==> Ran patch() for berkeley-db
==> berkeley-db: Executing phase: 'autoreconf'
==> berkeley-db: Executing phase: 'configure'
==> berkeley-db: Executing phase: 'build'
==> berkeley-db: Executing phase: 'install'
==> berkeley-db: Successfully installed berkeley-db-18.1.40-zvomhrsz6eq2eheahcltf5geqg4qvgy4
  Stage: 0.58s.  Autoreconf: 0.00s.  Configure: 7.45s.  Build: 5.12s.  Install: 0.23s.  Post-install: 0.02s.  Total: 13.42s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/berkeley-db-18.1.40-zvomhrsz6eq2eheahcltf5geqg4qvgy4
==> Installing zlib-ng-2.2.3-fee66bphgi6vvktq5447ber3qq3poomd [17/94]
==> No binary for zlib-ng-2.2.3-fee66bphgi6vvktq5447ber3qq3poomd found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2fb245c35082fe9ea7a22b332730f63cf1d42f04d84fe48294207d033cba4dd.tar.gz
==> No patches needed for zlib-ng
==> zlib-ng: Executing phase: 'autoreconf'
==> zlib-ng: Executing phase: 'configure'
==> zlib-ng: Executing phase: 'build'
==> zlib-ng: Executing phase: 'install'
==> zlib-ng: Successfully installed zlib-ng-2.2.3-fee66bphgi6vvktq5447ber3qq3poomd
  Stage: 0.04s.  Autoreconf: 0.00s.  Configure: 1.99s.  Build: 0.89s.  Install: 0.06s.  Post-install: 0.01s.  Total: 3.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-ng-2.2.3-fee66bphgi6vvktq5447ber3qq3poomd
==> Installing pkgconf-2.3.0-55ygkz4qqoy24rwqj7ec4trubo5qvoto [18/94]
==> No binary for pkgconf-2.3.0-55ygkz4qqoy24rwqj7ec4trubo5qvoto found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3a/3a9080ac51d03615e7c1910a0a2a8df08424892b5f13b0628a204d3fcce0ea8b.tar.xz
==> No patches needed for pkgconf
==> pkgconf: Executing phase: 'autoreconf'
==> pkgconf: Executing phase: 'configure'
==> pkgconf: Executing phase: 'build'
==> pkgconf: Executing phase: 'install'
==> pkgconf: Successfully installed pkgconf-2.3.0-55ygkz4qqoy24rwqj7ec4trubo5qvoto
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 1.57s.  Build: 0.80s.  Install: 0.14s.  Post-install: 0.01s.  Total: 2.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pkgconf-2.3.0-55ygkz4qqoy24rwqj7ec4trubo5qvoto
==> Installing xz-5.4.6-npt5525jxv3ludjpij6itprnddg7svjv [19/94]
==> No binary for xz-5.4.6-npt5525jxv3ludjpij6itprnddg7svjv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/91/913851b274e8e1d31781ec949f1c23e8dbcf0ecf6e73a2436dc21769dd3e6f49.tar.bz2
==> No patches needed for xz
==> xz: Executing phase: 'autoreconf'
==> xz: Executing phase: 'configure'
==> xz: Executing phase: 'build'
==> xz: Executing phase: 'install'
==> xz: Successfully installed xz-5.4.6-npt5525jxv3ludjpij6itprnddg7svjv
  Stage: 0.24s.  Autoreconf: 0.00s.  Configure: 4.41s.  Build: 2.52s.  Install: 0.75s.  Post-install: 0.04s.  Total: 7.99s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/xz-5.4.6-npt5525jxv3ludjpij6itprnddg7svjv
==> Installing libsigsegv-2.14-vgpsiy222rpyomihzovsebwtmgokv263 [20/94]
==> No binary for libsigsegv-2.14-vgpsiy222rpyomihzovsebwtmgokv263 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/cd/cdac3941803364cf81a908499beb79c200ead60b6b5b40cad124fd1e06caa295.tar.gz
==> No patches needed for libsigsegv
==> libsigsegv: Executing phase: 'autoreconf'
==> libsigsegv: Executing phase: 'configure'
==> libsigsegv: Executing phase: 'build'
==> libsigsegv: Executing phase: 'install'
==> libsigsegv: Successfully installed libsigsegv-2.14-vgpsiy222rpyomihzovsebwtmgokv263
  Stage: 0.01s.  Autoreconf: 0.00s.  Configure: 2.47s.  Build: 0.44s.  Install: 0.08s.  Post-install: 0.01s.  Total: 3.04s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libsigsegv-2.14-vgpsiy222rpyomihzovsebwtmgokv263
==> Installing libbsd-0.12.2-6lzvt5i5l74njnvdicvzqrct4deudqs5 [21/94]
==> No binary for libbsd-0.12.2-6lzvt5i5l74njnvdicvzqrct4deudqs5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b8/b88cc9163d0c652aaf39a99991d974ddba1c3a9711db8f1b5838af2a14731014.tar.xz
==> No patches needed for libbsd
==> libbsd: Executing phase: 'autoreconf'
==> libbsd: Executing phase: 'configure'
==> libbsd: Executing phase: 'build'
==> libbsd: Executing phase: 'install'
==> libbsd: Successfully installed libbsd-0.12.2-6lzvt5i5l74njnvdicvzqrct4deudqs5
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 3.72s.  Build: 1.02s.  Install: 0.19s.  Post-install: 0.04s.  Total: 5.02s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libbsd-0.12.2-6lzvt5i5l74njnvdicvzqrct4deudqs5
==> Installing diffutils-3.10-tcbdtvcizdorbpcs2nrzpucscmhhh3bf [22/94]
==> No binary for diffutils-3.10-tcbdtvcizdorbpcs2nrzpucscmhhh3bf found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/90/90e5e93cc724e4ebe12ede80df1634063c7a855692685919bfe60b556c9bd09e.tar.xz
==> No patches needed for diffutils
==> diffutils: Executing phase: 'autoreconf'
==> diffutils: Executing phase: 'configure'
==> diffutils: Executing phase: 'build'
==> diffutils: Executing phase: 'install'
==> diffutils: Successfully installed diffutils-3.10-tcbdtvcizdorbpcs2nrzpucscmhhh3bf
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 17.31s.  Build: 1.34s.  Install: 0.34s.  Post-install: 0.02s.  Total: 19.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/diffutils-3.10-tcbdtvcizdorbpcs2nrzpucscmhhh3bf
==> Installing pigz-2.8-cwctv5e4hl3kg2nkuengjoc7w7nkpdjw [23/94]
==> No binary for pigz-2.8-cwctv5e4hl3kg2nkuengjoc7w7nkpdjw found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2f/2f7f6a6986996d21cb8658535fff95f1c7107ddce22b5324f4b41890e2904706.tar.gz
==> No patches needed for pigz
==> pigz: Executing phase: 'edit'
==> pigz: Executing phase: 'build'
==> pigz: Executing phase: 'install'
==> pigz: Successfully installed pigz-2.8-cwctv5e4hl3kg2nkuengjoc7w7nkpdjw
  Stage: 0.01s.  Edit: 0.00s.  Build: 1.12s.  Install: 0.00s.  Post-install: 0.01s.  Total: 1.16s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pigz-2.8-cwctv5e4hl3kg2nkuengjoc7w7nkpdjw
==> Installing ncurses-6.5-mnnkm5ico2jjjckq63i5ltkytg6qbec7 [24/94]
==> No binary for ncurses-6.5-mnnkm5ico2jjjckq63i5ltkytg6qbec7 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/13/136d91bc269a9a5785e5f9e980bc76ab57428f604ce3e5a5a90cebc767971cc6.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/ncurses/rxvt_unicode_6_4.patch
==> ncurses: Executing phase: 'autoreconf'
==> ncurses: Executing phase: 'configure'
==> ncurses: Executing phase: 'build'
==> ncurses: Executing phase: 'install'
==> ncurses: Successfully installed ncurses-6.5-mnnkm5ico2jjjckq63i5ltkytg6qbec7
  Stage: 0.10s.  Autoreconf: 0.00s.  Configure: 19.31s.  Build: 13.49s.  Install: 3.59s.  Post-install: 0.35s.  Total: 36.88s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ncurses-6.5-mnnkm5ico2jjjckq63i5ltkytg6qbec7
==> Installing libpciaccess-0.17-t5s2afaghledhvd3sz2dgq5uabpfnxcp [25/94]
==> No binary for libpciaccess-0.17-t5s2afaghledhvd3sz2dgq5uabpfnxcp found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bf/bf6985a77d2ecb00e2c79da3edfb26b909178ffca3f2e9d14ed0620259ab733b.tar.gz
==> No patches needed for libpciaccess
==> libpciaccess: Executing phase: 'autoreconf'
==> libpciaccess: Executing phase: 'configure'
==> libpciaccess: Executing phase: 'build'
==> libpciaccess: Executing phase: 'install'
==> libpciaccess: Successfully installed libpciaccess-0.17-t5s2afaghledhvd3sz2dgq5uabpfnxcp
  Stage: 0.01s.  Autoreconf: 0.00s.  Configure: 2.47s.  Build: 0.66s.  Install: 0.11s.  Post-install: 0.01s.  Total: 3.29s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libpciaccess-0.17-t5s2afaghledhvd3sz2dgq5uabpfnxcp
==> Installing swig-4.1.1-q2qukjnblb7seipp7vygnou46rjjnwbc [26/94]
==> No binary for swig-4.1.1-q2qukjnblb7seipp7vygnou46rjjnwbc found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2af08aced8fcd65cdb5cc62426768914bedc735b1c250325203716f78e39ac9b.tar.gz
==> No patches needed for swig
==> swig: Executing phase: 'autoreconf'
==> swig: Executing phase: 'configure'
==> swig: Executing phase: 'build'
==> swig: Executing phase: 'install'
==> swig: Successfully installed swig-4.1.1-q2qukjnblb7seipp7vygnou46rjjnwbc
  Stage: 0.19s.  Autoreconf: 0.00s.  Configure: 3.67s.  Build: 3.95s.  Install: 1.83s.  Post-install: 0.11s.  Total: 9.78s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/swig-4.1.1-q2qukjnblb7seipp7vygnou46rjjnwbc
==> Installing util-linux-uuid-2.40.2-iqusx67def7dqzrfebpspiae27oxuglu [27/94]
==> No binary for util-linux-uuid-2.40.2-iqusx67def7dqzrfebpspiae27oxuglu found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/7b/7bec316b713a14c6be1a5721aa0e56a3b6170277329e6e1f1a56013cc91eece0.tar.gz
==> No patches needed for util-linux-uuid
==> util-linux-uuid: Executing phase: 'autoreconf'
==> util-linux-uuid: Executing phase: 'configure'
==> util-linux-uuid: Executing phase: 'build'
==> util-linux-uuid: Executing phase: 'install'
==> util-linux-uuid: Successfully installed util-linux-uuid-2.40.2-iqusx67def7dqzrfebpspiae27oxuglu
  Stage: 0.44s.  Autoreconf: 0.00s.  Configure: 9.55s.  Build: 0.53s.  Install: 0.27s.  Post-install: 0.03s.  Total: 10.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/util-linux-uuid-2.40.2-iqusx67def7dqzrfebpspiae27oxuglu
==> Installing libxml2-2.13.5-rvtke7y2k45foykl6jqywadsgkyvsdlo [28/94]
==> No binary for libxml2-2.13.5-rvtke7y2k45foykl6jqywadsgkyvsdlo found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/74/74fc163217a3964257d3be39af943e08861263c4231f9ef5b496b6f6d4c7b2b6.tar.xz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/96/96151685cec997e1f9f3387e3626d61e6284d4d6e66e0e440c209286c03e9cc7.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-xmlts-rvtke7y2k45foykl6jqywadsgkyvsdlo/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-libxml2-2.13.5-rvtke7y2k45foykl6jqywadsgkyvsdlo/spack-src/xmlconf
==> Ran patch() for libxml2
==> libxml2: Executing phase: 'autoreconf'
==> libxml2: Executing phase: 'configure'
==> libxml2: Executing phase: 'build'
==> libxml2: Executing phase: 'install'
==> libxml2: Successfully installed libxml2-2.13.5-rvtke7y2k45foykl6jqywadsgkyvsdlo
  Stage: 0.41s.  Autoreconf: 0.00s.  Configure: 2.21s.  Build: 4.71s.  Install: 0.18s.  Post-install: 0.03s.  Total: 7.58s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libxml2-2.13.5-rvtke7y2k45foykl6jqywadsgkyvsdlo
==> Installing expat-2.6.4-yh47db5tdprbrv3c47rf2wcgxvefyohj [29/94]
==> No binary for expat-2.6.4-yh47db5tdprbrv3c47rf2wcgxvefyohj found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8d/8dc480b796163d4436e6f1352e71800a774f73dbae213f1860b60607d2a83ada.tar.bz2
==> No patches needed for expat
==> expat: Executing phase: 'autoreconf'
==> expat: Executing phase: 'configure'
==> expat: Executing phase: 'build'
==> expat: Executing phase: 'install'
==> expat: Successfully installed expat-2.6.4-yh47db5tdprbrv3c47rf2wcgxvefyohj
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 2.76s.  Build: 3.61s.  Install: 0.16s.  Post-install: 0.01s.  Total: 6.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/expat-2.6.4-yh47db5tdprbrv3c47rf2wcgxvefyohj
==> Installing bzip2-1.0.8-okkd53l5rh4e3qrdyfjrqjgeu5ym7uv4 [30/94]
==> No binary for bzip2-1.0.8-okkd53l5rh4e3qrdyfjrqjgeu5ym7uv4 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/ab/ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269.tar.gz
==> Ran patch() for bzip2
==> bzip2: Executing phase: 'install'
==> bzip2: Successfully installed bzip2-1.0.8-okkd53l5rh4e3qrdyfjrqjgeu5ym7uv4
  Stage: 0.03s.  Install: 1.57s.  Post-install: 0.01s.  Total: 1.62s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/bzip2-1.0.8-okkd53l5rh4e3qrdyfjrqjgeu5ym7uv4
==> Installing m4-1.4.19-tt2tbil2775z74srwsmcsuqxclq4tw5j [31/94]
==> No binary for m4-1.4.19-tt2tbil2775z74srwsmcsuqxclq4tw5j found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3be4a26d825ffdfda52a56fc43246456989a3630093cced3fbddf4771ee58a70.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.1.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/m4/checks-198.sysval.2.patch
==> Ran patch() for m4
==> m4: Executing phase: 'autoreconf'
==> m4: Executing phase: 'configure'
==> m4: Executing phase: 'build'
==> m4: Executing phase: 'install'
==> m4: Successfully installed m4-1.4.19-tt2tbil2775z74srwsmcsuqxclq4tw5j
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 20.85s.  Build: 2.88s.  Install: 0.38s.  Post-install: 0.02s.  Total: 24.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/m4-1.4.19-tt2tbil2775z74srwsmcsuqxclq4tw5j
==> Installing nghttp2-1.64.0-llf77qntkr6ew7gysopo3utw2bsmeteg [32/94]
==> No binary for nghttp2-1.64.0-llf77qntkr6ew7gysopo3utw2bsmeteg found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/20/20e73f3cf9db3f05988996ac8b3a99ed529f4565ca91a49eb0550498e10621e8.tar.gz
==> No patches needed for nghttp2
==> nghttp2: Executing phase: 'autoreconf'
==> nghttp2: Executing phase: 'configure'
==> nghttp2: Executing phase: 'build'
==> nghttp2: Executing phase: 'install'
==> nghttp2: Successfully installed nghttp2-1.64.0-llf77qntkr6ew7gysopo3utw2bsmeteg
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 5.81s.  Build: 2.43s.  Install: 0.18s.  Post-install: 0.01s.  Total: 8.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/nghttp2-1.64.0-llf77qntkr6ew7gysopo3utw2bsmeteg
==> Installing readline-8.2-ikgen2ozruy5jk73hn36lv3ksbokuuy3 [33/94]
==> No binary for readline-8.2-ikgen2ozruy5jk73hn36lv3ksbokuuy3 found: installing from source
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
==> readline: Successfully installed readline-8.2-ikgen2ozruy5jk73hn36lv3ksbokuuy3
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 3.24s.  Build: 1.08s.  Install: 0.09s.  Post-install: 0.02s.  Total: 4.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/readline-8.2-ikgen2ozruy5jk73hn36lv3ksbokuuy3
==> Installing libedit-3.1-20240808-cmvzezqfs53uy2rj273rtb2ffyjdaqwb [34/94]
==> No binary for libedit-3.1-20240808-cmvzezqfs53uy2rj273rtb2ffyjdaqwb found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/5f/5f0573349d77c4a48967191cdd6634dd7aa5f6398c6a57fe037cc02696d6099f.tar.gz
==> No patches needed for libedit
==> libedit: Executing phase: 'autoreconf'
==> libedit: Executing phase: 'configure'
==> libedit: Executing phase: 'build'
==> libedit: Executing phase: 'install'
==> libedit: Successfully installed libedit-3.1-20240808-cmvzezqfs53uy2rj273rtb2ffyjdaqwb
  Stage: 0.02s.  Autoreconf: 0.00s.  Configure: 3.07s.  Build: 1.57s.  Install: 0.15s.  Post-install: 0.01s.  Total: 4.84s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libedit-3.1-20240808-cmvzezqfs53uy2rj273rtb2ffyjdaqwb
==> Installing cuda-11.6.2-uiawpskp4e2fobfsb7nxwrf6hg62h6t4 [35/94]
==> No binary for cuda-11.6.2-uiawpskp4e2fobfsb7nxwrf6hg62h6t4 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/99/99b7a73dcc52a52cef4c1fceb4a60c3015ac9b6404082c1677d9efdaba1d4593
==> No patches needed for cuda
==> cuda: Executing phase: 'install'
==> cuda: Successfully installed cuda-11.6.2-uiawpskp4e2fobfsb7nxwrf6hg62h6t4
  Stage: 11m 44.33s.  Install: 1m 10.32s.  Post-install: 5.64s.  Total: 13m 0.30s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cuda-11.6.2-uiawpskp4e2fobfsb7nxwrf6hg62h6t4
==> Installing tar-1.35-f4woecszfwsc3pdcfl6wex5mwk4s3wla [36/94]
==> No binary for tar-1.35-f4woecszfwsc3pdcfl6wex5mwk4s3wla found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/14/14d55e32063ea9526e057fbf35fcabd53378e769787eff7919c3755b02d2b57e.tar.gz
==> No patches needed for tar
==> tar: Executing phase: 'autoreconf'
==> tar: Executing phase: 'configure'
==> tar: Executing phase: 'build'
==> tar: Executing phase: 'install'
==> tar: Successfully installed tar-1.35-f4woecszfwsc3pdcfl6wex5mwk4s3wla
  Stage: 0.11s.  Autoreconf: 0.00s.  Configure: 21.31s.  Build: 2.12s.  Install: 0.30s.  Post-install: 0.01s.  Total: 23.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/tar-1.35-f4woecszfwsc3pdcfl6wex5mwk4s3wla
==> Installing bison-3.8.2-akwole77ewpmq4xlo5j5yldrpxgbo4cv [37/94]
==> No binary for bison-3.8.2-akwole77ewpmq4xlo5j5yldrpxgbo4cv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/06/06c9e13bdf7eb24d4ceb6b59205a4f67c2c7e7213119644430fe82fbd14a0abb.tar.gz
==> No patches needed for bison
==> bison: Executing phase: 'autoreconf'
==> bison: Executing phase: 'configure'
==> bison: Executing phase: 'build'
==> bison: Executing phase: 'install'
==> bison: Successfully installed bison-3.8.2-akwole77ewpmq4xlo5j5yldrpxgbo4cv
  Stage: 0.19s.  Autoreconf: 0.00s.  Configure: 16.74s.  Build: 1.53s.  Install: 0.63s.  Post-install: 0.05s.  Total: 19.18s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/bison-3.8.2-akwole77ewpmq4xlo5j5yldrpxgbo4cv
==> Installing sqlite-3.46.0-lgth4xktmqo72x3hmnx4rsfvh3yz3p4q [38/94]
==> No binary for sqlite-3.46.0-lgth4xktmqo72x3hmnx4rsfvh3yz3p4q found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/6f/6f8e6a7b335273748816f9b3b62bbdc372a889de8782d7f048c653a447417a7d.tar.gz
==> No patches needed for sqlite
==> sqlite: Executing phase: 'autoreconf'
==> sqlite: Executing phase: 'configure'
==> sqlite: Executing phase: 'build'
==> sqlite: Executing phase: 'install'
==> sqlite: Successfully installed sqlite-3.46.0-lgth4xktmqo72x3hmnx4rsfvh3yz3p4q
  Stage: 0.08s.  Autoreconf: 0.00s.  Configure: 1.96s.  Build: 1m 0.64s.  Install: 0.13s.  Post-install: 0.04s.  Total: 1m 2.86s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/sqlite-3.46.0-lgth4xktmqo72x3hmnx4rsfvh3yz3p4q
==> Installing gdbm-1.23-myq2kj7qudisrixwfvittwlvcgdityjg [39/94]
==> No binary for gdbm-1.23-myq2kj7qudisrixwfvittwlvcgdityjg found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/74/74b1081d21fff13ae4bd7c16e5d6e504a4c26f7cde1dca0d963a484174bbcacd.tar.gz
==> No patches needed for gdbm
==> gdbm: Executing phase: 'autoreconf'
==> gdbm: Executing phase: 'configure'
==> gdbm: Executing phase: 'build'
==> gdbm: Executing phase: 'install'
==> gdbm: Successfully installed gdbm-1.23-myq2kj7qudisrixwfvittwlvcgdityjg
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 2.63s.  Build: 1.55s.  Install: 0.37s.  Post-install: 0.02s.  Total: 4.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gdbm-1.23-myq2kj7qudisrixwfvittwlvcgdityjg
==> Installing hwloc-2.11.1-6p462t5royh767yylbsucsxjcixhdnho [40/94]
==> No binary for hwloc-2.11.1-6p462t5royh767yylbsucsxjcixhdnho found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9f/9f320925cfd0daeaf3a3d724c93e127ecac63750c623654dca0298504aac4c2c.tar.gz
==> No patches needed for hwloc
==> hwloc: Executing phase: 'autoreconf'
==> hwloc: Executing phase: 'configure'
==> hwloc: Executing phase: 'build'
==> hwloc: Executing phase: 'install'
==> hwloc: Successfully installed hwloc-2.11.1-6p462t5royh767yylbsucsxjcixhdnho
  Stage: 0.11s.  Autoreconf: 0.00s.  Configure: 7.46s.  Build: 5.50s.  Install: 0.45s.  Post-install: 0.08s.  Total: 13.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/hwloc-2.11.1-6p462t5royh767yylbsucsxjcixhdnho
==> Installing kokkos-nvcc-wrapper-4.4.01-kead26jeidudxxihozli24vh66i2cvp2 [41/94]
==> No binary for kokkos-nvcc-wrapper-4.4.01-kead26jeidudxxihozli24vh66i2cvp2 found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/3f/3f7096d17eaaa4004c7497ac082bf1ae3ff47b5104149e54af021a89414c3682.tar.gz
==> No patches needed for kokkos-nvcc-wrapper
==> kokkos-nvcc-wrapper: Executing phase: 'install'
==> kokkos-nvcc-wrapper: Successfully installed kokkos-nvcc-wrapper-4.4.01-kead26jeidudxxihozli24vh66i2cvp2
  Stage: 1.23s.  Install: 0.00s.  Post-install: 0.01s.  Total: 1.26s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/kokkos-nvcc-wrapper-4.4.01-kead26jeidudxxihozli24vh66i2cvp2
==> Installing gettext-0.23.1-iibwvqp2aui4d72wvnfif3pz26jn47ee [42/94]
==> No binary for gettext-0.23.1-iibwvqp2aui4d72wvnfif3pz26jn47ee found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c1/c1f97a72a7385b7e71dd07b5fea6cdaf12c9b88b564976b23bd8c11857af2970.tar.xz
==> Ran patch() for gettext
==> gettext: Executing phase: 'autoreconf'
==> gettext: Executing phase: 'configure'
==> gettext: Executing phase: 'build'
==> gettext: Executing phase: 'install'
==> gettext: Successfully installed gettext-0.23.1-iibwvqp2aui4d72wvnfif3pz26jn47ee
  Stage: 0.67s.  Autoreconf: 0.00s.  Configure: 1m 16.57s.  Build: 1m 9.58s.  Install: 7.63s.  Post-install: 0.30s.  Total: 2m 34.81s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gettext-0.23.1-iibwvqp2aui4d72wvnfif3pz26jn47ee
==> Installing perl-5.40.0-ubtfiz7ko7thunuj3hn7b6ldj6zj7oyp [43/94]
==> No binary for perl-5.40.0-ubtfiz7ko7thunuj3hn7b6ldj6zj7oyp found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c7/c740348f357396327a9795d3e8323bafd0fe8a5c7835fc1cbaba0cc8dfe7161f.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9d/9da50e155df72bce55cb69f51f1dbb4b62d23740fb99f6178bb27f22ebdf8a46.tar.gz
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-cpanm-ubtfiz7ko7thunuj3hn7b6ldj6zj7oyp/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-perl-5.40.0-ubtfiz7ko7thunuj3hn7b6ldj6zj7oyp/spack-src/cpanm/cpanm
==> Ran patch() for perl
==> perl: Executing phase: 'configure'
==> perl: Executing phase: 'build'
==> perl: Executing phase: 'install'
==> perl: Successfully installed perl-5.40.0-ubtfiz7ko7thunuj3hn7b6ldj6zj7oyp
  Stage: 0.50s.  Configure: 32.97s.  Build: 24.98s.  Install: 15.28s.  Post-install: 0.43s.  Total: 1m 14.19s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/perl-5.40.0-ubtfiz7ko7thunuj3hn7b6ldj6zj7oyp
==> Installing findutils-4.10.0-t6rlj6pjhpunhbv53bamtgy432qvfbyp [44/94]
==> No binary for findutils-4.10.0-t6rlj6pjhpunhbv53bamtgy432qvfbyp found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/13/1387e0b67ff247d2abde998f90dfbf70c1491391a59ddfecb8ae698789f0a4f5.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/findutils/nonnull.patch
==> findutils: Executing phase: 'autoreconf'
==> findutils: Executing phase: 'configure'
==> findutils: Executing phase: 'build'
==> findutils: Executing phase: 'install'
==> findutils: Successfully installed findutils-4.10.0-t6rlj6pjhpunhbv53bamtgy432qvfbyp
  Stage: 0.13s.  Autoreconf: 0.00s.  Configure: 25.22s.  Build: 2.61s.  Install: 0.79s.  Post-install: 0.03s.  Total: 28.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/findutils-4.10.0-t6rlj6pjhpunhbv53bamtgy432qvfbyp
==> Installing openssl-3.4.0-3wa6iqzckzluw5yf6qzitxrlb3f5stu3 [45/94]
==> No binary for openssl-3.4.0-3wa6iqzckzluw5yf6qzitxrlb3f5stu3 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e1/e15dda82fe2fe8139dc2ac21a36d4ca01d5313c75f99f46c4e8a27709b7294bf.tar.gz
==> Ran patch() for openssl
==> openssl: Executing phase: 'install'
==> openssl: Successfully installed openssl-3.4.0-3wa6iqzckzluw5yf6qzitxrlb3f5stu3
  Stage: 0.38s.  Install: 32.48s.  Post-install: 0.05s.  Total: 32.96s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openssl-3.4.0-3wa6iqzckzluw5yf6qzitxrlb3f5stu3
==> Installing libxcrypt-4.4.35-63v44vwgwzufyxsns76y7yr5lxtlztnz [46/94]
==> No binary for libxcrypt-4.4.35-63v44vwgwzufyxsns76y7yr5lxtlztnz found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a8/a8c935505b55f1df0d17f8bfd59468c7c6709a1d31831b0f8e3e045ab8fd455d.tar.xz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/libxcrypt/commit-95d56e0.patch
==> libxcrypt: Executing phase: 'autoreconf'
==> libxcrypt: Executing phase: 'configure'
==> libxcrypt: Executing phase: 'build'
==> libxcrypt: Executing phase: 'install'
==> libxcrypt: Successfully installed libxcrypt-4.4.35-63v44vwgwzufyxsns76y7yr5lxtlztnz
  Stage: 0.04s.  Autoreconf: 0.00s.  Configure: 2.95s.  Build: 1.51s.  Install: 0.13s.  Post-install: 0.01s.  Total: 4.68s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libxcrypt-4.4.35-63v44vwgwzufyxsns76y7yr5lxtlztnz
==> Installing autoconf-2.72-2if77cocnhn426zuhamho6mu5vnxmjcb [47/94]
==> No binary for autoconf-2.72-2if77cocnhn426zuhamho6mu5vnxmjcb found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/af/afb181a76e1ee72832f6581c0eddf8df032b83e2e0239ef79ebedc4467d92d6e.tar.gz
==> Ran patch() for autoconf
==> autoconf: Executing phase: 'autoreconf'
==> autoconf: Executing phase: 'configure'
==> autoconf: Executing phase: 'build'
==> autoconf: Executing phase: 'install'
==> autoconf: Successfully installed autoconf-2.72-2if77cocnhn426zuhamho6mu5vnxmjcb
  Stage: 0.06s.  Autoreconf: 0.00s.  Configure: 1.16s.  Build: 0.13s.  Install: 0.07s.  Post-install: 0.03s.  Total: 1.49s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/autoconf-2.72-2if77cocnhn426zuhamho6mu5vnxmjcb
==> Installing libtool-2.4.7-3lm3gceze6r667kacarqhcxzmlv4tgzq [48/94]
==> No binary for libtool-2.4.7-3lm3gceze6r667kacarqhcxzmlv4tgzq found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/04/04e96c2404ea70c590c546eba4202a4e12722c640016c12b9b2f1ce3d481e9a8.tar.gz
==> Ran patch() for libtool
==> libtool: Executing phase: 'autoreconf'
==> libtool: Executing phase: 'configure'
==> libtool: Executing phase: 'build'
==> libtool: Executing phase: 'install'
==> libtool: Successfully installed libtool-2.4.7-3lm3gceze6r667kacarqhcxzmlv4tgzq
  Stage: 0.05s.  Autoreconf: 0.00s.  Configure: 3.49s.  Build: 0.91s.  Install: 0.22s.  Post-install: 0.02s.  Total: 4.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libtool-2.4.7-3lm3gceze6r667kacarqhcxzmlv4tgzq
==> Installing curl-8.11.1-3p4ta2zqekjvuj3wmzjzlocthrnjn77n [49/94]
==> No binary for curl-8.11.1-3p4ta2zqekjvuj3wmzjzlocthrnjn77n found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/e9/e9773ad1dfa21aedbfe8e1ef24c9478fa780b1b3d4f763c98dd04629b5e43485.tar.bz2
==> No patches needed for curl
==> curl: Executing phase: 'autoreconf'
==> curl: Executing phase: 'configure'
==> curl: Executing phase: 'build'
==> curl: Executing phase: 'install'
==> curl: Successfully installed curl-8.11.1-3p4ta2zqekjvuj3wmzjzlocthrnjn77n
  Stage: 0.42s.  Autoreconf: 0.00s.  Configure: 10.85s.  Build: 4.95s.  Install: 0.37s.  Post-install: 0.02s.  Total: 16.66s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/curl-8.11.1-3p4ta2zqekjvuj3wmzjzlocthrnjn77n
==> Installing libevent-2.1.12-qvh47uw2m274dl3ovofrbcrqx7syw5ua [50/94]
==> No binary for libevent-2.1.12-qvh47uw2m274dl3ovofrbcrqx7syw5ua found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/92/92e6de1be9ec176428fd2367677e61ceffc2ee1cb119035037a27d346b0403bb.tar.gz
==> Ran patch() for libevent
==> libevent: Executing phase: 'autoreconf'
==> libevent: Executing phase: 'configure'
==> libevent: Executing phase: 'build'
==> libevent: Executing phase: 'install'
==> libevent: Successfully installed libevent-2.1.12-qvh47uw2m274dl3ovofrbcrqx7syw5ua
  Stage: 0.03s.  Autoreconf: 0.00s.  Configure: 6.09s.  Build: 3.01s.  Install: 0.32s.  Post-install: 0.03s.  Total: 9.52s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libevent-2.1.12-qvh47uw2m274dl3ovofrbcrqx7syw5ua
==> Installing krb5-1.21.3-lkeajphman7mmahj4pdcghs3opwz75ro [51/94]
==> No binary for krb5-1.21.3-lkeajphman7mmahj4pdcghs3opwz75ro found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b7/b7a4cd5ead67fb08b980b21abd150ff7217e85ea320c9ed0c6dadd304840ad35.tar.gz
==> Ran patch() for krb5
==> krb5: Executing phase: 'autoreconf'
==> krb5: Executing phase: 'configure'
==> krb5: Executing phase: 'build'
==> krb5: Executing phase: 'install'
==> krb5: Successfully installed krb5-1.21.3-lkeajphman7mmahj4pdcghs3opwz75ro
  Stage: 0.14s.  Autoreconf: 0.00s.  Configure: 7.76s.  Build: 10.24s.  Install: 0.60s.  Post-install: 0.05s.  Total: 18.85s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/krb5-1.21.3-lkeajphman7mmahj4pdcghs3opwz75ro
==> Installing python-3.11.7-dywhtfjir5tltbbwm2pai2k7vlofnhbq [52/94]
==> No binary for python-3.11.7-dywhtfjir5tltbbwm2pai2k7vlofnhbq found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/06/068c05f82262e57641bd93458dfa883128858f5f4997aad7a36fd25b13b29209.tgz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.7.4+-distutils-C++-testsuite.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/python-3.11-distutils-C++.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/tkinter-3.11.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/python/rpath-non-gcc.patch
==> Ran patch() for python
==> python: Executing phase: 'configure'
==> python: Executing phase: 'build'
==> python: Executing phase: 'install'
==> python: Successfully installed python-3.11.7-dywhtfjir5tltbbwm2pai2k7vlofnhbq
  Stage: 0.27s.  Configure: 19.17s.  Build: 17.90s.  Install: 4.57s.  Post-install: 1.25s.  Total: 43.25s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/python-3.11.7-dywhtfjir5tltbbwm2pai2k7vlofnhbq
==> Installing automake-1.16.5-kthkvnlpzdizfuuumug7bezmgl4yjpwh [53/94]
==> No binary for automake-1.16.5-kthkvnlpzdizfuuumug7bezmgl4yjpwh found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/07/07bd24ad08a64bc17250ce09ec56e921d6343903943e99ccf63bbf0705e34605.tar.gz
==> Ran patch() for automake
==> automake: Executing phase: 'autoreconf'
==> automake: Executing phase: 'configure'
==> automake: Executing phase: 'build'
==> automake: Executing phase: 'install'
==> automake: Successfully installed automake-1.16.5-kthkvnlpzdizfuuumug7bezmgl4yjpwh
  Stage: 0.07s.  Autoreconf: 0.00s.  Configure: 1.21s.  Build: 0.22s.  Install: 0.09s.  Post-install: 0.03s.  Total: 1.65s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/automake-1.16.5-kthkvnlpzdizfuuumug7bezmgl4yjpwh
==> Installing cmake-3.31.2-t3chheiyltzzgis2qnvg74es4o4fuwl7 [54/94]
==> No binary for cmake-3.31.2-t3chheiyltzzgis2qnvg74es4o4fuwl7 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/42/42abb3f48f37dbd739cdfeb19d3712db0c5935ed5c2aef6c340f9ae9114238a2.tar.gz
==> No patches needed for cmake
==> cmake: Executing phase: 'bootstrap'
==> cmake: Executing phase: 'build'
==> cmake: Executing phase: 'install'
==> cmake: Successfully installed cmake-3.31.2-t3chheiyltzzgis2qnvg74es4o4fuwl7
  Stage: 0.42s.  Bootstrap: 42.87s.  Build: 1m 50.18s.  Install: 2.28s.  Post-install: 1.94s.  Total: 2m 37.74s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cmake-3.31.2-t3chheiyltzzgis2qnvg74es4o4fuwl7
==> Installing pmix-5.0.5-ezowhgylszylj6uf7krzzwlu4mvvyvco [55/94]
==> No binary for pmix-5.0.5-ezowhgylszylj6uf7krzzwlu4mvvyvco found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/a1/a12e148c8ec4b032593a2c465a762e93c43ad715f3ceb9fbc038525613b0c70d.tar.bz2
==> No patches needed for pmix
==> pmix: Executing phase: 'autoreconf'
==> pmix: Executing phase: 'configure'
==> pmix: Executing phase: 'build'
==> pmix: Executing phase: 'install'
==> pmix: Successfully installed pmix-5.0.5-ezowhgylszylj6uf7krzzwlu4mvvyvco
  Stage: 0.82s.  Autoreconf: 0.00s.  Configure: 12.16s.  Build: 39.53s.  Install: 1.83s.  Post-install: 0.09s.  Total: 54.48s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pmix-5.0.5-ezowhgylszylj6uf7krzzwlu4mvvyvco
==> Installing openssh-9.9p1-er3acfzc37gmfpkp4m6d2znqohlrsybl [56/94]
==> No binary for openssh-9.9p1-er3acfzc37gmfpkp4m6d2znqohlrsybl found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/b3/b343fbcdbff87f15b1986e6e15d6d4fc9a7d36066be6b7fb507087ba8f966c02.tar.gz
==> Ran patch() for openssh
==> openssh: Executing phase: 'autoreconf'
==> openssh: Executing phase: 'configure'
==> openssh: Executing phase: 'build'
==> openssh: Executing phase: 'install'
==> openssh: Successfully installed openssh-9.9p1-er3acfzc37gmfpkp4m6d2znqohlrsybl
  Stage: 0.06s.  Autoreconf: 0.00s.  Configure: 20.38s.  Build: 2.99s.  Install: 0.30s.  Post-install: 0.03s.  Total: 23.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openssh-9.9p1-er3acfzc37gmfpkp4m6d2znqohlrsybl
==> Installing python-venv-1.0-bhm43xq3zf4tznbqpnhdj4hadogind34 [57/94]
==> No binary for python-venv-1.0-bhm43xq3zf4tznbqpnhdj4hadogind34 found: installing from source
==> No patches needed for python-venv
==> python-venv: Executing phase: 'install'
==> python-venv: Successfully installed python-venv-1.0-bhm43xq3zf4tznbqpnhdj4hadogind34
  Stage: 0.00s.  Install: 0.03s.  Post-install: 0.02s.  Total: 0.10s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/python-venv-1.0-bhm43xq3zf4tznbqpnhdj4hadogind34
==> Installing re2c-3.1-znu2v3y35zdqxsmbhx3jwmmpombi76h5 [58/94]
==> No binary for re2c-3.1-znu2v3y35zdqxsmbhx3jwmmpombi76h5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0a/0ac299ad359e3f512b06a99397d025cfff81d3be34464ded0656f8a96676c029.tar.xz
==> No patches needed for re2c
==> re2c: Executing phase: 'autoreconf'
==> re2c: Executing phase: 'configure'
==> re2c: Executing phase: 'build'
==> re2c: Executing phase: 'install'
==> re2c: Successfully installed re2c-3.1-znu2v3y35zdqxsmbhx3jwmmpombi76h5
  Stage: 0.10s.  Autoreconf: 0.00s.  Configure: 2.32s.  Build: 14.27s.  Install: 0.21s.  Post-install: 0.10s.  Total: 17.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/re2c-3.1-znu2v3y35zdqxsmbhx3jwmmpombi76h5
==> Installing esp-121Lin-if72u3me6tbabniri5z6ah5ygr6vvdan [59/94]
==> No binary for esp-121Lin-if72u3me6tbabniri5z6ah5ygr6vvdan found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c9/c9ed01f6acf2cc1b0d2a035a563efa8e0ab5b857269fdd6776596abffc98dc89.tgz
==> No patches needed for esp
==> esp: Executing phase: 'install'
==> esp: Successfully installed esp-121Lin-if72u3me6tbabniri5z6ah5ygr6vvdan
  Stage: 6.61s.  Install: 0.33s.  Post-install: 0.85s.  Total: 7.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/esp-121Lin-if72u3me6tbabniri5z6ah5ygr6vvdan
==> Installing numactl-2.0.18-bcsz6eh32eclded5ya6r5kuvleelrfuu [60/94]
==> No binary for numactl-2.0.18-bcsz6eh32eclded5ya6r5kuvleelrfuu found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8c/8cd6c13f3096e9c2293c1d732f56e2aa37a7ada1a98deed3fac7bd6da1aaaaf6.tar.gz
==> No patches needed for numactl
==> numactl: Executing phase: 'autoreconf'
==> numactl: Executing phase: 'configure'
==> numactl: Executing phase: 'build'
==> numactl: Executing phase: 'install'
==> numactl: Successfully installed numactl-2.0.18-bcsz6eh32eclded5ya6r5kuvleelrfuu
  Stage: 0.01s.  Autoreconf: 3.16s.  Configure: 1.47s.  Build: 1.16s.  Install: 0.17s.  Post-install: 0.02s.  Total: 6.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/numactl-2.0.18-bcsz6eh32eclded5ya6r5kuvleelrfuu
==> Installing snappy-1.2.1-5ndkaq5ne2z5oiwalkcvbpxtyop25dct [61/94]
==> No binary for snappy-1.2.1-5ndkaq5ne2z5oiwalkcvbpxtyop25dct found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/73/736aeb64d86566d2236ddffa2865ee5d7a82d26c9016b36218fcc27ea4f09f86.tar.gz
==> No patches needed for snappy
==> snappy: Executing phase: 'cmake'
==> snappy: Executing phase: 'build'
==> snappy: Executing phase: 'install'
==> snappy: Successfully installed snappy-1.2.1-5ndkaq5ne2z5oiwalkcvbpxtyop25dct
  Stage: 0.02s.  Cmake: 1.65s.  Build: 1.18s.  Install: 0.03s.  Post-install: 0.01s.  Total: 2.94s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/snappy-1.2.1-5ndkaq5ne2z5oiwalkcvbpxtyop25dct
==> Installing metis-5.1.0-7i6j6aupbjpbichycprrgckxc22fzg33 [62/94]
==> No binary for metis-5.1.0-7i6j6aupbjpbichycprrgckxc22fzg33 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/76/76faebe03f6c963127dbb73c13eab58c9a3faeae48779f049066a21c087c5db2.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_path.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/install_gklib_defs_rename.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/metis/gklib_nomisleadingindentation_warning.patch
==> Ran patch() for metis
==> metis: Executing phase: 'cmake'
==> metis: Executing phase: 'build'
==> metis: Executing phase: 'install'
==> metis: Successfully installed metis-5.1.0-7i6j6aupbjpbichycprrgckxc22fzg33
  Stage: 0.10s.  Cmake: 0.37s.  Build: 1.42s.  Install: 0.07s.  Post-install: 0.02s.  Total: 2.03s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-7i6j6aupbjpbichycprrgckxc22fzg33
==> Installing arborx-v1.1-p5ldijwa5kkbmdywaakgyauvoueb22c5 [63/94]
==> No binary for arborx-v1.1-p5ldijwa5kkbmdywaakgyauvoueb22c5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2b/2b5f2d2d5cec57c52f470c2bf4f42621b40271f870b4f80cb57e52df1acd90ce.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/plato/packages/arborx/v1.1-header_only.patch
==> arborx: Executing phase: 'cmake'
==> arborx: Executing phase: 'build'
==> arborx: Executing phase: 'install'
==> arborx: Successfully installed arborx-v1.1-p5ldijwa5kkbmdywaakgyauvoueb22c5
  Stage: 0.01s.  Cmake: 0.13s.  Build: 0.02s.  Install: 0.02s.  Post-install: 0.02s.  Total: 0.24s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/arborx-v1.1-p5ldijwa5kkbmdywaakgyauvoueb22c5
==> Installing netlib-lapack-3.12.0-lcamqvzslbzgombid64fij2wsaus4263 [64/94]
==> No binary for netlib-lapack-3.12.0-lcamqvzslbzgombid64fij2wsaus4263 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/ea/eac9570f8e0ad6f30ce4b963f4f033f0f643e7c3912fc9ee6cd99120675ad48b.tar.gz
==> Ran patch() for netlib-lapack
==> netlib-lapack: Executing phase: 'cmake'
==> netlib-lapack: Executing phase: 'build'
==> netlib-lapack: Executing phase: 'install'
==> netlib-lapack: Successfully installed netlib-lapack-3.12.0-lcamqvzslbzgombid64fij2wsaus4263
  Stage: 0.25s.  Cmake: 2.51s.  Build: 32.90s.  Install: 0.75s.  Post-install: 0.05s.  Total: 36.53s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netlib-lapack-3.12.0-lcamqvzslbzgombid64fij2wsaus4263
==> Installing libaec-1.0.6-e5lvqcqoafyayvuessi6wmg3pkjq5lym [65/94]
==> No binary for libaec-1.0.6-e5lvqcqoafyayvuessi6wmg3pkjq5lym found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/ab/abab8c237d85c982bb4d6bde9b03c1f3d611dcacbd58bca55afac2496d61d4be.tar.gz
==> No patches needed for libaec
==> libaec: Executing phase: 'cmake'
==> libaec: Executing phase: 'build'
==> libaec: Executing phase: 'install'
==> libaec: Successfully installed libaec-1.0.6-e5lvqcqoafyayvuessi6wmg3pkjq5lym
  Stage: 0.04s.  Cmake: 0.27s.  Build: 0.56s.  Install: 0.05s.  Post-install: 0.02s.  Total: 0.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/libaec-1.0.6-e5lvqcqoafyayvuessi6wmg3pkjq5lym
==> Installing jsoncpp-1.9.6-gwn5iwcbgotphe3hnzaj5koyjdjuneyq [66/94]
==> No binary for jsoncpp-1.9.6-gwn5iwcbgotphe3hnzaj5koyjdjuneyq found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f9/f93b6dd7ce796b13d02c108bc9f79812245a82e577581c4c9aabe57075c90ea2.tar.gz
==> No patches needed for jsoncpp
==> jsoncpp: Executing phase: 'cmake'
==> jsoncpp: Executing phase: 'build'
==> jsoncpp: Executing phase: 'install'
==> jsoncpp: Successfully installed jsoncpp-1.9.6-gwn5iwcbgotphe3hnzaj5koyjdjuneyq
  Stage: 0.01s.  Cmake: 0.50s.  Build: 2.38s.  Install: 0.04s.  Post-install: 0.03s.  Total: 3.00s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.6-gwn5iwcbgotphe3hnzaj5koyjdjuneyq
==> Installing googletest-1.15.2-kla5xxeqbrogxx6sp4jbgv5fmgf2ram5 [67/94]
==> No binary for googletest-1.15.2-kla5xxeqbrogxx6sp4jbgv5fmgf2ram5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/7b/7b42b4d6ed48810c5362c265a17faebe90dc2373c885e5216439d37927f02926.tar.gz
==> No patches needed for googletest
==> googletest: Executing phase: 'cmake'
==> googletest: Executing phase: 'build'
==> googletest: Executing phase: 'install'
==> googletest: Successfully installed googletest-1.15.2-kla5xxeqbrogxx6sp4jbgv5fmgf2ram5
  Stage: 0.02s.  Cmake: 0.27s.  Build: 11.48s.  Install: 0.05s.  Post-install: 0.03s.  Total: 11.89s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/googletest-1.15.2-kla5xxeqbrogxx6sp4jbgv5fmgf2ram5
==> Installing py-pip-24.3.1-jzrtudva5xtlyuybauk5kaqkiivq33is [68/94]
==> No binary for py-pip-24.3.1-jzrtudva5xtlyuybauk5kaqkiivq33is found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/37/3790624780082365f47549d032f3770eeb2b1e8bd1f7b2e02dace1afa361b4ed.whl
==> No patches needed for py-pip
==> py-pip: Executing phase: 'install'
==> py-pip: Successfully installed py-pip-24.3.1-jzrtudva5xtlyuybauk5kaqkiivq33is
  Stage: 0.01s.  Install: 1.63s.  Post-install: 0.14s.  Total: 1.83s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-pip-24.3.1-jzrtudva5xtlyuybauk5kaqkiivq33is
==> Installing ninja-1.12.1-lbexbjb456e6zrioma65n6puj6oenkpe [69/94]
==> No binary for ninja-1.12.1-lbexbjb456e6zrioma65n6puj6oenkpe found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/82/821bdff48a3f683bc4bb3b6f0b5fe7b2d647cf65d52aeb63328c91a6c6df285a.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/81/81964fe578e9bd7c94dfdb09c8e4d6e6759e19967e397dbea48d1c10e45d0df2.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/93/93f4bb3234c3af04e2454c6f0ef2eca3107edd4537a70151ea66f1a1d4c22dad
==> Moving resource stage
	source: /tmp/hansen/spack-stage/resource-googletest-lbexbjb456e6zrioma65n6puj6oenkpe/spack-src/
	destination: /tmp/hansen/spack-stage/spack-stage-ninja-1.12.1-lbexbjb456e6zrioma65n6puj6oenkpe/spack-src/gtest
==> Applied patch https://github.com/ninja-build/ninja/commit/f14a949534d673f847c407644441c8f37e130ce9.patch?full_index=1
==> ninja: Executing phase: 'configure'
==> ninja: Executing phase: 'install'
==> ninja: Successfully installed ninja-1.12.1-lbexbjb456e6zrioma65n6puj6oenkpe
  Stage: 0.04s.  Configure: 16.29s.  Install: 0.01s.  Post-install: 0.03s.  Total: 16.43s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ninja-1.12.1-lbexbjb456e6zrioma65n6puj6oenkpe
==> Installing openmpi-5.0.6-hiad6hxulut3hjttiay2z444c5pwhmno [70/94]
==> No binary for openmpi-5.0.6-hiad6hxulut3hjttiay2z444c5pwhmno found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bd/bd4183fcbc43477c254799b429df1a6e576c042e74a2d2f8b37d537b2ff98157.tar.bz2
==> No patches needed for openmpi
==> openmpi: Executing phase: 'autoreconf'
==> openmpi: Executing phase: 'configure'
==> openmpi: Executing phase: 'build'
==> openmpi: Executing phase: 'install'
==> openmpi: Successfully installed openmpi-5.0.6-hiad6hxulut3hjttiay2z444c5pwhmno
  Stage: 3.94s.  Autoreconf: 0.00s.  Configure: 50.69s.  Build: 1m 33.24s.  Install: 9.71s.  Post-install: 0.41s.  Total: 2m 38.13s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openmpi-5.0.6-hiad6hxulut3hjttiay2z444c5pwhmno
==> Installing c-blosc-1.21.5-r2ydwomvkdi7qieyo5dhk2cja2o7akza [71/94]
==> No binary for c-blosc-1.21.5-r2ydwomvkdi7qieyo5dhk2cja2o7akza found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/32/32e61961bbf81ffea6ff30e9d70fca36c86178afd3e3cfa13376adec8c687509.tar.gz
==> No patches needed for c-blosc
==> c-blosc: Executing phase: 'cmake'
==> c-blosc: Executing phase: 'build'
==> c-blosc: Executing phase: 'install'
==> c-blosc: Successfully installed c-blosc-1.21.5-r2ydwomvkdi7qieyo5dhk2cja2o7akza
  Stage: 0.05s.  Cmake: 0.22s.  Build: 0.69s.  Install: 0.04s.  Post-install: 0.02s.  Total: 1.06s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/c-blosc-1.21.5-r2ydwomvkdi7qieyo5dhk2cja2o7akza
==> Installing Tpmumps-3.0.4-w74o3ku536y2l6ggcqeh3ph6sbh3jsxk [72/94]
==> No binary for Tpmumps-3.0.4-w74o3ku536y2l6ggcqeh3ph6sbh3jsxk found: installing from source
==> No patches needed for Tpmumps
==> Tpmumps: Executing phase: 'autoreconf'
==> Tpmumps: Executing phase: 'configure'
==> Tpmumps: Executing phase: 'build'
==> Tpmumps: Executing phase: 'install'
==> Tpmumps: Successfully installed Tpmumps-3.0.4-w74o3ku536y2l6ggcqeh3ph6sbh3jsxk
  Stage: 1.59s.  Autoreconf: 1.47s.  Configure: 2.18s.  Build: 11.61s.  Install: 0.08s.  Post-install: 0.02s.  Total: 17.01s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/Tpmumps-3.0.4-w74o3ku536y2l6ggcqeh3ph6sbh3jsxk
==> Installing py-wheel-0.41.2-3qwwio5zmcmss4xjso5lndz45lonfoih [73/94]
==> No binary for py-wheel-0.41.2-3qwwio5zmcmss4xjso5lndz45lonfoih found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/75/75909db2664838d015e3d9139004ee16711748a52c8f336b52882266540215d8.whl
==> No patches needed for py-wheel
==> py-wheel: Executing phase: 'install'
==> py-wheel: Successfully installed py-wheel-0.41.2-3qwwio5zmcmss4xjso5lndz45lonfoih
  Stage: 0.00s.  Install: 0.31s.  Post-install: 0.03s.  Total: 0.39s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-wheel-0.41.2-3qwwio5zmcmss4xjso5lndz45lonfoih
==> Installing py-setuptools-69.2.0-cu7l6ga3x3jdnczh67tyfec4tiu3in7t [74/94]
==> No binary for py-setuptools-69.2.0-cu7l6ga3x3jdnczh67tyfec4tiu3in7t found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c2/c21c49fb1042386df081cb5d86759792ab89efca84cf114889191cd09aacc80c.whl
==> No patches needed for py-setuptools
==> py-setuptools: Executing phase: 'install'
==> py-setuptools: Successfully installed py-setuptools-69.2.0-cu7l6ga3x3jdnczh67tyfec4tiu3in7t
  Stage: 0.01s.  Install: 0.65s.  Post-install: 0.09s.  Total: 0.80s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-setuptools-69.2.0-cu7l6ga3x3jdnczh67tyfec4tiu3in7t
==> Installing parmetis-4.0.3-dl7qtixst4tzs6cuewiim7awc3lgamj5 [75/94]
==> No binary for parmetis-4.0.3-dl7qtixst4tzs6cuewiim7awc3lgamj5 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/f2/f2d9a231b7cf97f1fee6e8c9663113ebf6c240d407d3c118c55b3633d6be6e5f.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/enable_external_metis.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-1c1a9fd0f408dc4d42c57f5c3ee6ace411eb222b.patch
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/parmetis/pkg-parmetis-82409d68aa1d6cbc70740d0f35024aae17f7d5cb.patch
==> parmetis: Executing phase: 'cmake'
==> parmetis: Executing phase: 'build'
==> parmetis: Executing phase: 'install'
==> parmetis: Successfully installed parmetis-4.0.3-dl7qtixst4tzs6cuewiim7awc3lgamj5
  Stage: 0.07s.  Cmake: 0.27s.  Build: 1.18s.  Install: 0.06s.  Post-install: 0.03s.  Total: 1.69s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-dl7qtixst4tzs6cuewiim7awc3lgamj5
==> Installing parallel-netcdf-1.14.0-or677zq2zjpdgkfygc35rzakquqlnq56 [76/94]
==> No binary for parallel-netcdf-1.14.0-or677zq2zjpdgkfygc35rzakquqlnq56 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/57/575f189fb01c53f93b3d6ae0e506f46e19694807c81af0b9548e947995acf704.tar.gz
==> No patches needed for parallel-netcdf
==> parallel-netcdf: Executing phase: 'autoreconf'
==> parallel-netcdf: Executing phase: 'configure'
==> parallel-netcdf: Executing phase: 'build'
==> parallel-netcdf: Executing phase: 'install'
==> parallel-netcdf: Successfully installed parallel-netcdf-1.14.0-or677zq2zjpdgkfygc35rzakquqlnq56
  Stage: 0.04s.  Autoreconf: 0.00s.  Configure: 10.22s.  Build: 31.22s.  Install: 0.51s.  Post-install: 0.05s.  Total: 42.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.14.0-or677zq2zjpdgkfygc35rzakquqlnq56
==> Installing amgx-2.3.0-oa6vjr6jbkb5eoiarfq3vwf5boip7lle [77/94]
==> No binary for amgx-2.3.0-oa6vjr6jbkb5eoiarfq3vwf5boip7lle found: installing from source
==> Fetching https://mirror.spack.io/_source-cache/archive/41/419b3cd5bd3eb3469cbef79d64a8d19d5db88dd5cce809e49cac6fc4fc2edff1.tar.gz
==> No patches needed for amgx
==> amgx: Executing phase: 'cmake'
==> amgx: Executing phase: 'build'
==> amgx: Executing phase: 'install'
==> amgx: Successfully installed amgx-2.3.0-oa6vjr6jbkb5eoiarfq3vwf5boip7lle
  Stage: 6.29s.  Cmake: 3.94s.  Build: 5m 25.78s.  Install: 2.93s.  Post-install: 4.44s.  Total: 5m 43.46s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/amgx-2.3.0-oa6vjr6jbkb5eoiarfq3vwf5boip7lle
==> Installing hdf5-1.12.2-n6joqijtv2wq7js4nptha4xrs5vxvzj7 [78/94]
==> No binary for hdf5-1.12.2-n6joqijtv2wq7js4nptha4xrs5vxvzj7 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/2a/2a89af03d56ce7502dcae18232c241281ad1773561ec00c0f0e8ee2463910f14.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/hdf5/find_package_zlib.patch
==> Ran patch() for hdf5
==> hdf5: Executing phase: 'cmake'
==> hdf5: Executing phase: 'build'
==> hdf5: Executing phase: 'install'
==> hdf5: Successfully installed hdf5-1.12.2-n6joqijtv2wq7js4nptha4xrs5vxvzj7
  Stage: 0.19s.  Cmake: 9.47s.  Build: 36.36s.  Install: 6.13s.  Post-install: 0.37s.  Total: 52.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/hdf5-1.12.2-n6joqijtv2wq7js4nptha4xrs5vxvzj7
==> Installing ipopt-3.14.5-n2elef7gvouebrulbo76xynizdxumof7 [79/94]
==> No binary for ipopt-3.14.5-n2elef7gvouebrulbo76xynizdxumof7 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/9e/9ebbbbf14a64e998e3fba5d2662a8f9bd03f97b1406017e78ae54e5d105ae932.tar.gz
==> No patches needed for ipopt
==> ipopt: Executing phase: 'autoreconf'
==> ipopt: Executing phase: 'configure'
==> ipopt: Executing phase: 'build'
==> ipopt: Executing phase: 'install'
==> ipopt: Successfully installed ipopt-3.14.5-n2elef7gvouebrulbo76xynizdxumof7
  Stage: 0.04s.  Autoreconf: 0.00s.  Configure: 23.45s.  Build: 1m 34.58s.  Install: 0.47s.  Post-install: 0.03s.  Total: 1m 58.63s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-n2elef7gvouebrulbo76xynizdxumof7
==> Installing py-flit-core-3.9.0-qzykykhrklwxde4omtpq63h466fypmik [80/94]
==> No binary for py-flit-core-3.9.0-qzykykhrklwxde4omtpq63h466fypmik found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/72/72ad266176c4a3fcfab5f2930d76896059851240570ce9a98733b658cb786eba.tar.gz
==> No patches needed for py-flit-core
==> py-flit-core: Executing phase: 'install'
==> py-flit-core: Successfully installed py-flit-core-3.9.0-qzykykhrklwxde4omtpq63h466fypmik
  Stage: 0.01s.  Install: 0.48s.  Post-install: 0.04s.  Total: 0.57s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-flit-core-3.9.0-qzykykhrklwxde4omtpq63h466fypmik
==> Installing meson-1.5.1-poqclitsxkrvs63c7rt4zbxhjlujdw6p [81/94]
==> No binary for meson-1.5.1-poqclitsxkrvs63c7rt4zbxhjlujdw6p found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/55/55f6acd5bf72c14d4aa5a781993633f84a1d117bdf2c2057735902ced9b81390.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/meson/rpath-0.64.patch
==> meson: Executing phase: 'install'
==> meson: Successfully installed meson-1.5.1-poqclitsxkrvs63c7rt4zbxhjlujdw6p
  Stage: 0.11s.  Install: 1.41s.  Post-install: 0.09s.  Total: 1.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/meson-1.5.1-poqclitsxkrvs63c7rt4zbxhjlujdw6p
==> Installing py-cython-3.0.11-q2p6sli6stc3clnprkwitptsj77bhz7j [82/94]
==> No binary for py-cython-3.0.11-q2p6sli6stc3clnprkwitptsj77bhz7j found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/71/7146dd2af8682b4ca61331851e6aebce9fe5158e75300343f80c07ca80b1faff.tar.gz
==> No patches needed for py-cython
==> py-cython: Executing phase: 'install'
==> py-cython: Successfully installed py-cython-3.0.11-q2p6sli6stc3clnprkwitptsj77bhz7j
  Stage: 0.06s.  Install: 2m 31.59s.  Post-install: 0.12s.  Total: 2m 31.82s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-cython-3.0.11-q2p6sli6stc3clnprkwitptsj77bhz7j
==> Installing netcdf-c-4.9.2-e5fgq6b523qcnzx7yqouagpcxdjfmyt3 [83/94]
==> No binary for netcdf-c-4.9.2-e5fgq6b523qcnzx7yqouagpcxdjfmyt3 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/bc/bc104d101278c68b303359b3dc4192f81592ae8640f1aee486921138f7f88cb7.tar.gz
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/01/0161eb870fdfaf61be9d70132c9447a537320342366362e76b8460c823bf95ca
==> Applied patch https://github.com/Unidata/netcdf-c/commit/f8904d5a1d89420dde0f9d2c0e051ba08d08e086.patch?full_index=1
==> netcdf-c: Executing phase: 'autoreconf'
==> netcdf-c: Executing phase: 'configure'
==> netcdf-c: Executing phase: 'build'
==> netcdf-c: Executing phase: 'install'
==> netcdf-c: Successfully installed netcdf-c-4.9.2-e5fgq6b523qcnzx7yqouagpcxdjfmyt3
  Stage: 0.21s.  Autoreconf: 0.00s.  Configure: 9.20s.  Build: 11.03s.  Install: 0.60s.  Post-install: 0.04s.  Total: 21.23s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-e5fgq6b523qcnzx7yqouagpcxdjfmyt3
==> Installing cgns-4.4.0-6r4qj5zny7bp3dxmzrzz336vecz5ojiv [84/94]
==> No binary for cgns-4.4.0-6r4qj5zny7bp3dxmzrzz336vecz5ojiv found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/3b/3b0615d1e6b566aa8772616ba5fd9ca4eca1a600720e36eadd914be348925fe2.tar.gz
==> No patches needed for cgns
==> cgns: Executing phase: 'cmake'
==> cgns: Executing phase: 'build'
==> cgns: Executing phase: 'install'
==> cgns: Successfully installed cgns-4.4.0-6r4qj5zny7bp3dxmzrzz336vecz5ojiv
  Stage: 0.03s.  Cmake: 0.87s.  Build: 24.25s.  Install: 0.09s.  Post-install: 0.04s.  Total: 25.40s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cgns-4.4.0-6r4qj5zny7bp3dxmzrzz336vecz5ojiv
==> Installing matio-1.5.26-k52urj4sd53xho4w5pyc5pnstrqyjbkb [85/94]
==> No binary for matio-1.5.26-k52urj4sd53xho4w5pyc5pnstrqyjbkb found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/8b/8b47c29f58e468dba7a5555371c6a72ad4c6aa8b15f459b2b0b65a303c063933.tar.gz
==> Ran patch() for matio
==> matio: Executing phase: 'autoreconf'
==> matio: Executing phase: 'configure'
==> matio: Executing phase: 'build'
==> matio: Executing phase: 'install'
==> matio: Successfully installed matio-1.5.26-k52urj4sd53xho4w5pyc5pnstrqyjbkb
  Stage: 0.09s.  Autoreconf: 0.00s.  Configure: 3.57s.  Build: 14.48s.  Install: 0.12s.  Post-install: 0.04s.  Total: 18.44s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/matio-1.5.26-k52urj4sd53xho4w5pyc5pnstrqyjbkb
==> Installing py-packaging-24.2-qvuzk3g7k7oemnbwxmi3guy6sz4gbr76 [86/94]
==> No binary for py-packaging-24.2-qvuzk3g7k7oemnbwxmi3guy6sz4gbr76 found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/c2/c228a6dc5e932d346bc5739379109d49e8853dd8223571c7c5b55260edc0b97f.tar.gz
==> No patches needed for py-packaging
==> py-packaging: Executing phase: 'install'
==> py-packaging: Successfully installed py-packaging-24.2-qvuzk3g7k7oemnbwxmi3guy6sz4gbr76
  Stage: 0.01s.  Install: 0.47s.  Post-install: 0.02s.  Total: 0.56s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-packaging-24.2-qvuzk3g7k7oemnbwxmi3guy6sz4gbr76
==> Installing trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy [87/94]
==> No binary for trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/56/5651f1f967217a807f2c418a73b7e649532824dbf2742fa517951d6cc11518fb.tar.gz
==> No patches needed for trilinos
==> trilinos: Executing phase: 'cmake'
==> trilinos: Executing phase: 'build'
==> trilinos: Executing phase: 'install'
==> trilinos: Successfully installed trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy
  Stage: 1.97s.  Cmake: 31.25s.  Build: 31m 32.45s.  Install: 30.82s.  Post-install: 4.22s.  Total: 32m 41.11s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy
==> Installing py-pyproject-metadata-0.7.1-3jdeq7lezgunnadk6wtr33y22fbxi5ct [88/94]
==> No binary for py-pyproject-metadata-0.7.1-3jdeq7lezgunnadk6wtr33y22fbxi5ct found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/0a/0a94f18b108b9b21f3a26a3d541f056c34edcb17dc872a144a15618fed7aef67.tar.gz
==> No patches needed for py-pyproject-metadata
==> py-pyproject-metadata: Executing phase: 'install'
==> py-pyproject-metadata: Successfully installed py-pyproject-metadata-0.7.1-3jdeq7lezgunnadk6wtr33y22fbxi5ct
  Stage: 0.01s.  Install: 0.59s.  Post-install: 0.02s.  Total: 0.67s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-pyproject-metadata-0.7.1-3jdeq7lezgunnadk6wtr33y22fbxi5ct
==> Installing py-meson-python-0.16.0-q3qeba5vmwde43khwqextz2r7hn3nvwq [89/94]
==> No binary for py-meson-python-0.16.0-q3qeba5vmwde43khwqextz2r7hn3nvwq found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/90/9068c17e36c89d6c7ff709fffb2a8a9925e8cd0b02629728e5ceaf2ec505cb5f.tar.gz
==> No patches needed for py-meson-python
==> py-meson-python: Executing phase: 'install'
==> py-meson-python: Successfully installed py-meson-python-0.16.0-q3qeba5vmwde43khwqextz2r7hn3nvwq
  Stage: 0.01s.  Install: 0.88s.  Post-install: 0.02s.  Total: 0.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-meson-python-0.16.0-q3qeba5vmwde43khwqextz2r7hn3nvwq
==> Installing py-numpy-2.2.0-putipw54kemextaks2byf3npdtb63z2e [90/94]
==> No binary for py-numpy-2.2.0-putipw54kemextaks2byf3npdtb63z2e found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/14/140dd80ff8981a583a60980be1a655068f8adebf7a45a06a6858c873fcdcd4a0.tar.gz
==> Applied patch /projects/NT_Morph/spack/var/spack/repos/builtin/packages/py-numpy/check_executables.patch
==> py-numpy: Executing phase: 'install'
==> py-numpy: Successfully installed py-numpy-2.2.0-putipw54kemextaks2byf3npdtb63z2e
  Stage: 0.25s.  Install: 43.47s.  Post-install: 0.25s.  Total: 44.05s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/py-numpy-2.2.0-putipw54kemextaks2byf3npdtb63z2e
==> Installing nlopt-2.9.1-nrzhyeypo6lowymyzb6zkdh4clmw746e [91/94]
==> No binary for nlopt-2.9.1-nrzhyeypo6lowymyzb6zkdh4clmw746e found: installing from source
==> Using cached archive: /projects/NT_Morph/spack/var/spack/cache/_source-cache/archive/1e/1e6c33f8cbdc4138d525f3326c231f14ed50d99345561e85285638c49b64ee93.tar.gz
==> No patches needed for nlopt
==> nlopt: Executing phase: 'cmake'
==> nlopt: Executing phase: 'build'
==> nlopt: Executing phase: 'install'
==> nlopt: Successfully installed nlopt-2.9.1-nrzhyeypo6lowymyzb6zkdh4clmw746e
  Stage: 0.02s.  Cmake: 1.45s.  Build: 5.34s.  Install: 0.05s.  Post-install: 0.03s.  Total: 6.97s
[+] /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/nlopt-2.9.1-nrzhyeypo6lowymyzb6zkdh4clmw746e
==> Installing platoengine-develop-nuszvidlcq45p7edel25j3e557wth73v [92/94]
==> No binary for platoengine-develop-nuszvidlcq45p7edel25j3e557wth73v found: installing from source
==> No patches needed for platoengine
==> platoengine: Executing phase: 'cmake'
==> platoengine: Executing phase: 'build'
==> Error: ProcessError: Command exited with status 2:
    '/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/gmake-4.4.1-jmtjg7vbcut232i573dsiaz4jq3beyuz/bin/make' '-j16'

11 errors found in build log:
     1474    cd /projects/NT_Morph/engine/build/apps/services/unittest && /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11
             .4.0/openmpi-5.0.6-hiad6hxulut3hjttiay2z444c5pwhmno/bin/mpic++ -DB
             OOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBUILD_I
             N_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP_EN
             ABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DEPENDENCE -DSTK
             _ENABLED -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-ca
             scadelake/gcc-11.4.0/esp-121Lin-if72u3me6tbabniri5z6ah5ygr6vvdan/i
             nclude -I/projects/NT_Morph/engine/apps -I/projects/NT_Morph/spack
             /opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-n
             2elef7gvouebrulbo76xynizdxumof7/include -I/projects/NT_Morph/engin
             e/base/src/analyze -I/projects/NT_Morph/engine/base/src/optimize -
             I/projects/NT_Morph/engine/base/src/operations -I/projects/NT_Morp
             h/engine/base/src/tools -I/projects/NT_Morph/engine/base/src/proxy
              -I/projects/NT_Morph/engine/base/src/models -I/projects/NT_Morph/
             engine/base/src/data_layer -I/projects/NT_Morph/engine/base/src/in
             put_generator -I/projects/NT_Morph/engine/base/src/Filters -I/proj
             ects/NT_Morph/engine/base/src/interface -I/projects/NT_Morph/engin
             e/base/src/geometry/ESP -I/projects/NT_Morph/engine/base/src/Engin
             eInterfaceToPlatoSubproblemLibrary -I/projects/NT_Morph/engine/bas
             e/src/PlatoSubproblemLibrary/Agent -I/projects/NT_Morph/engine/bas
             e/src/PlatoSubproblemLibrary/BoundedSupportFunction -I/projects/NT
             _Morph/engine/base/src/PlatoSubproblemLibrary/DiscreteGlobalOptimi
             zation -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary
             /Example -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibra
             ry/Filter -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibr
             ary/Geometry -I/projects/NT_Morph/engine/base/src/PlatoSubproblemL
             ibrary/Helper -I/projects/NT_Morph/engine/base/src/PlatoSubproblem
             Library/ParameterData -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/SpatialSearching -I/projects/NT_Morph/engine/base/
             src/xtk -I/projects/NT_Morph/engine/apps/services/unittest -I/proj
             ects/NT_Morph/engine/base/src/prune/main -I/projects/NT_Morph/engi
             ne/base/src/support_structure/main -I/projects/NT_Morph/engine/bas
             e/src/DecomposeMesh -I/projects/NT_Morph/engine/apps/services -I/p
             rojects/NT_Morph/engine/apps/services/proxy -I/projects/NT_Morph/e
             ngine/base/src/PlatoSubproblemLibraryInterface -I/projects/NT_Morp
             h/engine/base/src/PlatoSubproblemLibrary/AbstractInterface -I/proj
             ects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/ActivationFun
             ction -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/
             DataLossFunction -I/projects/NT_Morph/engine/base/src/PlatoSubprob
             lemLibrary/DataOrganizer -I/projects/NT_Morph/engine/base/src/Plat
             oSubproblemLibrary/DecisionMetric -I/projects/NT_Morph/engine/base
             /src/PlatoSubproblemLibrary/DistanceVoting -I/projects/NT_Morph/en
             gine/base/src/PlatoSubproblemLibrary/Eigen -I/projects/NT_Morph/en
             gine/base/src/PlatoSubproblemLibrary/Graph -I/projects/NT_Morph/en
             gine/base/src/PlatoSubproblemLibrary/InputOutput -I/projects/NT_Mo
             rph/engine/base/src/PlatoSubproblemLibrary/InvertibleUnitRange -I/
             projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/LearningP
             reprocessor -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLi
             brary/NeighborsSearching -I/projects/NT_Morph/engine/base/src/Plat
             oSubproblemLibrary/NodeSetMatching -I/projects/NT_Morph/engine/bas
             e/src/PlatoSubproblemLibrary/SupervisedLearning -I/projects/NT_Mor
             ph/engine/base/src/PlatoSubproblemLibrary/VectorKernel -isystem /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/include -
             isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-casca
             delake/gcc-11.4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64/in
             clude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.0
             4-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-e5fgq6b523qcnzx7yqouagpcxd
             jfmyt3/include -isystem /projects/NT_Morph/spack/opt/spack/linux-u
             buntu24.04-cascadelake/gcc-11.4.0/hwloc-2.11.1-6p462t5royh767yylbs
             ucsxjcixhdnho/include -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu24.04-cascadelake/gcc-11.4.0/openblas-0.3.28-rzrngv3xo
             34q3bwyn574sunnrcdvsmpa/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netlib-lapack-3
             .12.0-lcamqvzslbzgombid64fij2wsaus4263/include -isystem /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/
             metis-5.1.0-7i6j6aupbjpbichycprrgckxc22fzg33/include -isystem /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-1
             1.4.0/parmetis-4.0.3-dl7qtixst4tzs6cuewiim7awc3lgamj5/include -isy
             stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadel
             ake/gcc-11.4.0/zlib-1.3.1-7a4jd4kjfb4ibj2jxkif5q4bhu7unejy/include
              -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cas
             cadelake/gcc-11.4.0/parallel-netcdf-1.14.0-or677zq2zjpdgkfygc35rza
             kquqlnq56/include -isystem /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu24.04-cascadelake/gcc-11.4.0/cgns-4.4.0-6r4qj5zny7bp3dxmzr
             zz336vecz5ojiv/include -isystem /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu24.04-cascadelake/gcc-11.4.0/googletest-1.15.2-kla5xx
             eqbrogxx6sp4jbgv5fmgf2ram5/include -march=skylake-avx512 -mtune=sk
             ylake-avx512  -extended-lambda -Wext-lambda-captures-this -arch=sm
             _86   -fPIC -fpermissive --expt-extended-lambda --expt-relaxed-con
             stexpr -lgfortran -O2 -g -DNDEBUG -march=skylake-avx512 -mtune=sky
             lake-avx512 -extended-lambda -Wext-lambda-captures-this -arch=sm_8
             6 -MD -MT apps/services/unittest/CMakeFiles/PlatoMainUnitTester.di
             r/Plato_Test_LinearAlgebra.cpp.o -MF CMakeFiles/PlatoMainUnitTeste
             r.dir/Plato_Test_LinearAlgebra.cpp.o.d -o CMakeFiles/PlatoMainUnit
             Tester.dir/Plato_Test_LinearAlgebra.cpp.o -c /projects/NT_Morph/en
             gine/apps/services/unittest/Plato_Test_LinearAlgebra.cpp
     1475    c2uxtu3adthbubb64/lib/libboost_stacktrace_addr2line-mt.so /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.
             0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64/lib/libboost_stack
             trace_addr2line.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             24.04-cascadelake/gcc-11.4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3ad
             thbubb64/lib/libboost_stacktrace_backtrace-mt.so /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1
             .86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64/lib/libboost_stacktrace_bac
             ktrace.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cas
             cadelake/gcc-11.4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64/
             lib/libboost_stacktrace_basic-mt.so /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-ydrgrzx
             ij44ld6jc2uxtu3adthbubb64/lib/libboost_stacktrace_basic.so /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4
             .0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64/lib/libboost_stac
             ktrace_noop-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             4.04-cascadelake/gcc-11.4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adt
             hbubb64/lib/libboost_stacktrace_noop.so /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-ydr
             grzxij44ld6jc2uxtu3adthbubb64/lib/libboost_system-mt.so /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/
             boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64/lib/libboost_system.
             so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelak
             e/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/
             libkokkossimd.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6
             a7oyzzwcx3fiwy/lib/libkokkosalgorithms.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libkokkoscontainers.so
             .15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascade
             lake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/l
             ib/libkokkoscore.so.15.0 /usr/lib/x86_64-linux-gnu/libdl.a /projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4
             .0/hwloc-2.11.1-6p462t5royh767yylbsucsxjcixhdnho/lib/libhwloc.so /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-11.4.0/cuda-11.6.2-uiawpskp4e2fobfsb7nxwrf6hg62h6t4/lib64/libcub
             las.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascad
             elake/gcc-11.4.0/cuda-11.6.2-uiawpskp4e2fobfsb7nxwrf6hg62h6t4/lib6
             4/libcublasLt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24
             .04-cascadelake/gcc-11.4.0/cuda-11.6.2-uiawpskp4e2fobfsb7nxwrf6hg6
             2h6t4/lib64/libculibos.a /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu24.04-cascadelake/gcc-11.4.0/cuda-11.6.2-uiawpskp4e2fobfsb7n
             xwrf6hg62h6t4/lib64/libcufft.so /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu24.04-cascadelake/gcc-11.4.0/cuda-11.6.2-uiawpskp4e2f
             obfsb7nxwrf6hg62h6t4/lib64/libcudart.so
     1476    make[2]: Leaving directory '/projects/NT_Morph/engine/build'
     1477    [ 51%] Built target PlatoServices
     1478    [ 51%] Building CXX object apps/services/unittest/CMakeFiles/Plato
             MainUnitTester.dir/Plato_Test_OptimizersIO.cpp.o
     1479    cd /projects/NT_Morph/engine/build/apps/services/unittest && /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11
             .4.0/openmpi-5.0.6-hiad6hxulut3hjttiay2z444c5pwhmno/bin/mpic++ -DB
             OOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBUILD_I
             N_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP_EN
             ABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DEPENDENCE -DSTK
             _ENABLED -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-ca
             scadelake/gcc-11.4.0/esp-121Lin-if72u3me6tbabniri5z6ah5ygr6vvdan/i
             nclude -I/projects/NT_Morph/engine/apps -I/projects/NT_Morph/spack
             /opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-n
             2elef7gvouebrulbo76xynizdxumof7/include -I/projects/NT_Morph/engin
             e/base/src/analyze -I/projects/NT_Morph/engine/base/src/optimize -
             I/projects/NT_Morph/engine/base/src/operations -I/projects/NT_Morp
             h/engine/base/src/tools -I/projects/NT_Morph/engine/base/src/proxy
              -I/projects/NT_Morph/engine/base/src/models -I/projects/NT_Morph/
             engine/base/src/data_layer -I/projects/NT_Morph/engine/base/src/in
             put_generator -I/projects/NT_Morph/engine/base/src/Filters -I/proj
             ects/NT_Morph/engine/base/src/interface -I/projects/NT_Morph/engin
             e/base/src/geometry/ESP -I/projects/NT_Morph/engine/base/src/Engin
             eInterfaceToPlatoSubproblemLibrary -I/projects/NT_Morph/engine/bas
             e/src/PlatoSubproblemLibrary/Agent -I/projects/NT_Morph/engine/bas
             e/src/PlatoSubproblemLibrary/BoundedSupportFunction -I/projects/NT
             _Morph/engine/base/src/PlatoSubproblemLibrary/DiscreteGlobalOptimi
             zation -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary
             /Example -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibra
             ry/Filter -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibr
             ary/Geometry -I/projects/NT_Morph/engine/base/src/PlatoSubproblemL
             ibrary/Helper -I/projects/NT_Morph/engine/base/src/PlatoSubproblem
             Library/ParameterData -I/projects/NT_Morph/engine/base/src/PlatoSu
             bproblemLibrary/SpatialSearching -I/projects/NT_Morph/engine/base/
             src/xtk -I/projects/NT_Morph/engine/apps/services/unittest -I/proj
             ects/NT_Morph/engine/base/src/prune/main -I/projects/NT_Morph/engi
             ne/base/src/support_structure/main -I/projects/NT_Morph/engine/bas
             e/src/DecomposeMesh -I/projects/NT_Morph/engine/apps/services -I/p
             rojects/NT_Morph/engine/apps/services/proxy -I/projects/NT_Morph/e
             ngine/base/src/PlatoSubproblemLibraryInterface -I/projects/NT_Morp
             h/engine/base/src/PlatoSubproblemLibrary/AbstractInterface -I/proj
             ects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/ActivationFun
             ction -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/
             DataLossFunction -I/projects/NT_Morph/engine/base/src/PlatoSubprob
             lemLibrary/DataOrganizer -I/projects/NT_Morph/engine/base/src/Plat
             oSubproblemLibrary/DecisionMetric -I/projects/NT_Morph/engine/base
             /src/PlatoSubproblemLibrary/DistanceVoting -I/projects/NT_Morph/en
             gine/base/src/PlatoSubproblemLibrary/Eigen -I/projects/NT_Morph/en
             gine/base/src/PlatoSubproblemLibrary/Graph -I/projects/NT_Morph/en
             gine/base/src/PlatoSubproblemLibrary/InputOutput -I/projects/NT_Mo
             rph/engine/base/src/PlatoSubproblemLibrary/InvertibleUnitRange -I/
             projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/LearningP
             reprocessor -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLi
             brary/NeighborsSearching -I/projects/NT_Morph/engine/base/src/Plat
             oSubproblemLibrary/NodeSetMatching -I/projects/NT_Morph/engine/bas
             e/src/PlatoSubproblemLibrary/SupervisedLearning -I/projects/NT_Mor
             ph/engine/base/src/PlatoSubproblemLibrary/VectorKernel -isystem /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/include -
             isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-casca
             delake/gcc-11.4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64/in
             clude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.0
             4-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-e5fgq6b523qcnzx7yqouagpcxd
             jfmyt3/include -isystem /projects/NT_Morph/spack/opt/spack/linux-u
             buntu24.04-cascadelake/gcc-11.4.0/hwloc-2.11.1-6p462t5royh767yylbs
             ucsxjcixhdnho/include -isystem /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu24.04-cascadelake/gcc-11.4.0/openblas-0.3.28-rzrngv3xo
             34q3bwyn574sunnrcdvsmpa/include -isystem /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netlib-lapack-3
             .12.0-lcamqvzslbzgombid64fij2wsaus4263/include -isystem /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/
             metis-5.1.0-7i6j6aupbjpbichycprrgckxc22fzg33/include -isystem /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-1
             1.4.0/parmetis-4.0.3-dl7qtixst4tzs6cuewiim7awc3lgamj5/include -isy
             stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadel
             ake/gcc-11.4.0/zlib-1.3.1-7a4jd4kjfb4ibj2jxkif5q4bhu7unejy/include
              -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cas
             cadelake/gcc-11.4.0/parallel-netcdf-1.14.0-or677zq2zjpdgkfygc35rza
             kquqlnq56/include -isystem /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu24.04-cascadelake/gcc-11.4.0/cgns-4.4.0-6r4qj5zny7bp3dxmzr
             zz336vecz5ojiv/include -isystem /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu24.04-cascadelake/gcc-11.4.0/googletest-1.15.2-kla5xx
             eqbrogxx6sp4jbgv5fmgf2ram5/include -march=skylake-avx512 -mtune=sk
             ylake-avx512  -extended-lambda -Wext-lambda-captures-this -arch=sm
             _86   -fPIC -fpermissive --expt-extended-lambda --expt-relaxed-con
             stexpr -lgfortran -O2 -g -DNDEBUG -march=skylake-avx512 -mtune=sky
             lake-avx512 -extended-lambda -Wext-lambda-captures-this -arch=sm_8
             6 -MD -MT apps/services/unittest/CMakeFiles/PlatoMainUnitTester.di
             r/Plato_Test_OptimizersIO.cpp.o -MF CMakeFiles/PlatoMainUnitTester
             .dir/Plato_Test_OptimizersIO.cpp.o.d -o CMakeFiles/PlatoMainUnitTe
             ster.dir/Plato_Test_OptimizersIO.cpp.o -c /projects/NT_Morph/engin
             e/apps/services/unittest/Plato_Test_OptimizersIO.cpp
  >> 1480    /projects/NT_Morph/engine/apps/services/unittest/Plato_UnitTestUti
             ls.hpp(70): error: namespace "std" has no member "setprecision"
     1481    
  >> 1482    /projects/NT_Morph/engine/apps/services/unittest/Plato_UnitTestUti
             ls.hpp(82): error: namespace "std" has no member "setprecision"
     1483    
     1484    2 errors detected in the compilation of "/projects/NT_Morph/engine
             /apps/services/unittest/Plato_Test_Hessian.cpp".
  >> 1485    make[2]: *** [apps/services/unittest/CMakeFiles/PlatoMainUnitTeste
             r.dir/build.make:208: apps/services/unittest/CMakeFiles/PlatoMainU
             nitTester.dir/Plato_Test_Hessian.cpp.o] Error 2
     1486    make[2]: *** Waiting for unfinished jobs....
     1487    [ 51%] Building CXX object base/src/input_generator/CMakeFiles/XML
             Generator.dir/XMLGeneratorMaterialFunctionInterface.cpp.o
     1488    cd /projects/NT_Morph/engine/build/base/src/input_generator && /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-
             11.4.0/openmpi-5.0.6-hiad6hxulut3hjttiay2z444c5pwhmno/bin/mpic++ -
             DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBUILD
             _IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP_
             ENABLED -DKOKKOS_DEPENDENCE -DSTK_ENABLED -DUSING_OPEN_MPI -I/proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11
             .4.0/esp-121Lin-if72u3me6tbabniri5z6ah5ygr6vvdan/include -I/projec
             ts/NT_Morph/engine/apps -I/projects/NT_Morph/spack/opt/spack/linux
             -ubuntu24.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-n2elef7gvouebrulb
             o76xynizdxumof7/include -I/projects/NT_Morph/engine/base/src/analy
             ze -I/projects/NT_Morph/engine/base/src/optimize -I/projects/NT_Mo
             rph/engine/base/src/operations -I/projects/NT_Morph/engine/base/sr
             c/tools -I/projects/NT_Morph/engine/base/src/proxy -I/projects/NT_
             Morph/engine/base/src/models -I/projects/NT_Morph/engine/base/src/
             data_layer -I/projects/NT_Morph/engine/base/src/input_generator -I
             /projects/NT_Morph/engine/base/src/Filters -I/projects/NT_Morph/en
             gine/base/src/interface -I/projects/NT_Morph/engine/base/src/geome
             try/ESP -I/projects/NT_Morph/engine/base/src/EngineInterfaceToPlat
             oSubproblemLibrary -I/projects/NT_Morph/engine/base/src/PlatoSubpr
             oblemLibrary/Agent -I/projects/NT_Morph/engine/base/src/PlatoSubpr
             oblemLibrary/BoundedSupportFunction -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/DiscreteGlobalOptimization -I/projec
             ts/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Example -I/proj
             ects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Filter -I/pro
             jects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Geometry -I/
             projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Helper -I
             /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Paramete
             rData -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/
             SpatialSearching -I/projects/NT_Morph/engine/base/src/xtk -I/proje
             cts/NT_Morph/engine/apps/services/unittest -I/projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/jsoncpp-1.9
             .6-gwn5iwcbgotphe3hnzaj5koyjdjuneyq/include -isystem /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/include -isystem /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-
             11.4.0/netcdf-c-4.9.2-e5fgq6b523qcnzx7yqouagpcxdjfmyt3/include -is
             ystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascade
             lake/gcc-11.4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64/incl
             ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-
             cascadelake/gcc-11.4.0/hwloc-2.11.1-6p462t5royh767yylbsucsxjcixhdn
             ho/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u24.04-cascadelake/gcc-11.4.0/openblas-0.3.28-rzrngv3xo34q3bwyn574
             sunnrcdvsmpa/include -isystem /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu24.04-cascadelake/gcc-11.4.0/netlib-lapack-3.12.0-lcamq
             vzslbzgombid64fij2wsaus4263/include -isystem /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0
             -7i6j6aupbjpbichycprrgckxc22fzg33/include -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parme
             tis-4.0.3-dl7qtixst4tzs6cuewiim7awc3lgamj5/include -isystem /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.
             4.0/zlib-1.3.1-7a4jd4kjfb4ibj2jxkif5q4bhu7unejy/include -isystem /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-11.4.0/parallel-netcdf-1.14.0-or677zq2zjpdgkfygc35rzakquqlnq56/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.
             04-cascadelake/gcc-11.4.0/cgns-4.4.0-6r4qj5zny7bp3dxmzrzz336vecz5o
             jiv/include -march=skylake-avx512 -mtune=skylake-avx512  -extended
             -lambda -Wext-lambda-captures-this -arch=sm_86   -fPIC -fpermissiv
             e --expt-extended-lambda --expt-relaxed-constexpr -lgfortran -O2 -
             g -DNDEBUG -march=skylake-avx512 -mtune=skylake-avx512 -extended-l
             ambda -Wext-lambda-captures-this -arch=sm_86 -MD -MT base/src/inpu
             t_generator/CMakeFiles/XMLGenerator.dir/XMLGeneratorMaterialFuncti
             onInterface.cpp.o -MF CMakeFiles/XMLGenerator.dir/XMLGeneratorMate
             rialFunctionInterface.cpp.o.d -o CMakeFiles/XMLGenerator.dir/XMLGe
             neratorMaterialFunctionInterface.cpp.o -c /projects/NT_Morph/engin
             e/base/src/input_generator/XMLGeneratorMaterialFunctionInterface.c
             pp
  >> 1489    /projects/NT_Morph/engine/apps/services/unittest/Plato_UnitTestUti
             ls.hpp(70): error: namespace "std" has no member "setprecision"
     1490    
  >> 1491    /projects/NT_Morph/engine/apps/services/unittest/Plato_UnitTestUti
             ls.hpp(82): error: namespace "std" has no member "setprecision"
     1492    
     1493    2 errors detected in the compilation of "/projects/NT_Morph/engine
             /apps/services/unittest/Plato_Test_LinearAlgebra.cpp".
  >> 1494    make[2]: *** [apps/services/unittest/CMakeFiles/PlatoMainUnitTeste
             r.dir/build.make:264: apps/services/unittest/CMakeFiles/PlatoMainU
             nitTester.dir/Plato_Test_LinearAlgebra.cpp.o] Error 2
     1495    [ 51%] Building CXX object base/src/input_generator/CMakeFiles/XML
             Generator.dir/XMLGeneratorRandomInterfaceFileUtilities.cpp.o
     1496    cd /projects/NT_Morph/engine/build/base/src/input_generator && /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-
             11.4.0/openmpi-5.0.6-hiad6hxulut3hjttiay2z444c5pwhmno/bin/mpic++ -
             DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBUILD
             _IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP_
             ENABLED -DKOKKOS_DEPENDENCE -DSTK_ENABLED -DUSING_OPEN_MPI -I/proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11
             .4.0/esp-121Lin-if72u3me6tbabniri5z6ah5ygr6vvdan/include -I/projec
             ts/NT_Morph/engine/apps -I/projects/NT_Morph/spack/opt/spack/linux
             -ubuntu24.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-n2elef7gvouebrulb
             o76xynizdxumof7/include -I/projects/NT_Morph/engine/base/src/analy
             ze -I/projects/NT_Morph/engine/base/src/optimize -I/projects/NT_Mo
             rph/engine/base/src/operations -I/projects/NT_Morph/engine/base/sr
             c/tools -I/projects/NT_Morph/engine/base/src/proxy -I/projects/NT_
             Morph/engine/base/src/models -I/projects/NT_Morph/engine/base/src/
             data_layer -I/projects/NT_Morph/engine/base/src/input_generator -I
             /projects/NT_Morph/engine/base/src/Filters -I/projects/NT_Morph/en
             gine/base/src/interface -I/projects/NT_Morph/engine/base/src/geome
             try/ESP -I/projects/NT_Morph/engine/base/src/EngineInterfaceToPlat
             oSubproblemLibrary -I/projects/NT_Morph/engine/base/src/PlatoSubpr
             oblemLibrary/Agent -I/projects/NT_Morph/engine/base/src/PlatoSubpr
             oblemLibrary/BoundedSupportFunction -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/DiscreteGlobalOptimization -I/projec
             ts/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Example -I/proj
             ects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Filter -I/pro
             jects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Geometry -I/
             projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Helper -I
             /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Paramete
             rData -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/
             SpatialSearching -I/projects/NT_Morph/engine/base/src/xtk -I/proje
             cts/NT_Morph/engine/apps/services/unittest -I/projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/jsoncpp-1.9
             .6-gwn5iwcbgotphe3hnzaj5koyjdjuneyq/include -isystem /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/include -isystem /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-
             11.4.0/netcdf-c-4.9.2-e5fgq6b523qcnzx7yqouagpcxdjfmyt3/include -is
             ystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascade
             lake/gcc-11.4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64/incl
             ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-
             cascadelake/gcc-11.4.0/hwloc-2.11.1-6p462t5royh767yylbsucsxjcixhdn
             ho/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u24.04-cascadelake/gcc-11.4.0/openblas-0.3.28-rzrngv3xo34q3bwyn574
             sunnrcdvsmpa/include -isystem /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu24.04-cascadelake/gcc-11.4.0/netlib-lapack-3.12.0-lcamq
             vzslbzgombid64fij2wsaus4263/include -isystem /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0
             -7i6j6aupbjpbichycprrgckxc22fzg33/include -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parme
             tis-4.0.3-dl7qtixst4tzs6cuewiim7awc3lgamj5/include -isystem /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.
             4.0/zlib-1.3.1-7a4jd4kjfb4ibj2jxkif5q4bhu7unejy/include -isystem /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-11.4.0/parallel-netcdf-1.14.0-or677zq2zjpdgkfygc35rzakquqlnq56/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.
             04-cascadelake/gcc-11.4.0/cgns-4.4.0-6r4qj5zny7bp3dxmzrzz336vecz5o
             jiv/include -march=skylake-avx512 -mtune=skylake-avx512  -extended
             -lambda -Wext-lambda-captures-this -arch=sm_86   -fPIC -fpermissiv
             e --expt-extended-lambda --expt-relaxed-constexpr -lgfortran -O2 -
             g -DNDEBUG -march=skylake-avx512 -mtune=skylake-avx512 -extended-l
             ambda -Wext-lambda-captures-this -arch=sm_86 -MD -MT base/src/inpu
             t_generator/CMakeFiles/XMLGenerator.dir/XMLGeneratorRandomInterfac
             eFileUtilities.cpp.o -MF CMakeFiles/XMLGenerator.dir/XMLGeneratorR
             andomInterfaceFileUtilities.cpp.o.d -o CMakeFiles/XMLGenerator.dir
             /XMLGeneratorRandomInterfaceFileUtilities.cpp.o -c /projects/NT_Mo
             rph/engine/base/src/input_generator/XMLGeneratorRandomInterfaceFil
             eUtilities.cpp
     1497    [ 51%] Building CXX object base/src/input_generator/CMakeFiles/XML
             Generator.dir/XMLGeneratorPlatoMainInputFileUtilities.cpp.o
     1498    cd /projects/NT_Morph/engine/build/base/src/input_generator && /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-
             11.4.0/openmpi-5.0.6-hiad6hxulut3hjttiay2z444c5pwhmno/bin/mpic++ -
             DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBUILD
             _IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP_
             ENABLED -DKOKKOS_DEPENDENCE -DSTK_ENABLED -DUSING_OPEN_MPI -I/proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11
             .4.0/esp-121Lin-if72u3me6tbabniri5z6ah5ygr6vvdan/include -I/projec
             ts/NT_Morph/engine/apps -I/projects/NT_Morph/spack/opt/spack/linux
             -ubuntu24.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-n2elef7gvouebrulb
             o76xynizdxumof7/include -I/projects/NT_Morph/engine/base/src/analy
             ze -I/projects/NT_Morph/engine/base/src/optimize -I/projects/NT_Mo
             rph/engine/base/src/operations -I/projects/NT_Morph/engine/base/sr
             c/tools -I/projects/NT_Morph/engine/base/src/proxy -I/projects/NT_
             Morph/engine/base/src/models -I/projects/NT_Morph/engine/base/src/
             data_layer -I/projects/NT_Morph/engine/base/src/input_generator -I
             /projects/NT_Morph/engine/base/src/Filters -I/projects/NT_Morph/en
             gine/base/src/interface -I/projects/NT_Morph/engine/base/src/geome
             try/ESP -I/projects/NT_Morph/engine/base/src/EngineInterfaceToPlat
             oSubproblemLibrary -I/projects/NT_Morph/engine/base/src/PlatoSubpr
             oblemLibrary/Agent -I/projects/NT_Morph/engine/base/src/PlatoSubpr
             oblemLibrary/BoundedSupportFunction -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/DiscreteGlobalOptimization -I/projec
             ts/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Example -I/proj
             ects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Filter -I/pro
             jects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Geometry -I/
             projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Helper -I
             /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Paramete
             rData -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/
             SpatialSearching -I/projects/NT_Morph/engine/base/src/xtk -I/proje
             cts/NT_Morph/engine/apps/services/unittest -I/projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/jsoncpp-1.9
             .6-gwn5iwcbgotphe3hnzaj5koyjdjuneyq/include -isystem /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/include -isystem /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-
             11.4.0/netcdf-c-4.9.2-e5fgq6b523qcnzx7yqouagpcxdjfmyt3/include -is
             ystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascade
             lake/gcc-11.4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64/incl
             ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-
             cascadelake/gcc-11.4.0/hwloc-2.11.1-6p462t5royh767yylbsucsxjcixhdn
             ho/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u24.04-cascadelake/gcc-11.4.0/openblas-0.3.28-rzrngv3xo34q3bwyn574
             sunnrcdvsmpa/include -isystem /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu24.04-cascadelake/gcc-11.4.0/netlib-lapack-3.12.0-lcamq
             vzslbzgombid64fij2wsaus4263/include -isystem /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0
             -7i6j6aupbjpbichycprrgckxc22fzg33/include -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parme
             tis-4.0.3-dl7qtixst4tzs6cuewiim7awc3lgamj5/include -isystem /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.
             4.0/zlib-1.3.1-7a4jd4kjfb4ibj2jxkif5q4bhu7unejy/include -isystem /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-11.4.0/parallel-netcdf-1.14.0-or677zq2zjpdgkfygc35rzakquqlnq56/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.
             04-cascadelake/gcc-11.4.0/cgns-4.4.0-6r4qj5zny7bp3dxmzrzz336vecz5o
             jiv/include -march=skylake-avx512 -mtune=skylake-avx512  -extended
             -lambda -Wext-lambda-captures-this -arch=sm_86   -fPIC -fpermissiv
             e --expt-extended-lambda --expt-relaxed-constexpr -lgfortran -O2 -
             g -DNDEBUG -march=skylake-avx512 -mtune=skylake-avx512 -extended-l
             ambda -Wext-lambda-captures-this -arch=sm_86 -MD -MT base/src/inpu
             t_generator/CMakeFiles/XMLGenerator.dir/XMLGeneratorPlatoMainInput
             FileUtilities.cpp.o -MF CMakeFiles/XMLGenerator.dir/XMLGeneratorPl
             atoMainInputFileUtilities.cpp.o.d -o CMakeFiles/XMLGenerator.dir/X
             MLGeneratorPlatoMainInputFileUtilities.cpp.o -c /projects/NT_Morph
             /engine/base/src/input_generator/XMLGeneratorPlatoMainInputFileUti
             lities.cpp
     1499    [ 51%] Building CXX object base/src/input_generator/unittest/CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorRunMetadata.
             cpp.o
     1500    cd /projects/NT_Morph/engine/build/base/src/input_generator/unitte
             st && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascade
             lake/gcc-11.4.0/openmpi-5.0.6-hiad6hxulut3hjttiay2z444c5pwhmno/bin
             /mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LI
             B -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRU
             NE -DESP_ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DEPEN
             DENCE -DSTK_ENABLED -DUSING_OPEN_MPI -I/projects/NT_Morph/spack/op
             t/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/esp-121Lin-if72u3
             me6tbabniri5z6ah5ygr6vvdan/include -I/projects/NT_Morph/engine/app
             s -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadela
             ke/gcc-11.4.0/ipopt-3.14.5-n2elef7gvouebrulbo76xynizdxumof7/includ
             e -I/projects/NT_Morph/engine/base/src/analyze -I/projects/NT_Morp
             h/engine/base/src/optimize -I/projects/NT_Morph/engine/base/src/op
             erations -I/projects/NT_Morph/engine/base/src/tools -I/projects/NT
             _Morph/engine/base/src/proxy -I/projects/NT_Morph/engine/base/src/
             models -I/projects/NT_Morph/engine/base/src/data_layer -I/projects
             /NT_Morph/engine/base/src/input_generator -I/projects/NT_Morph/eng
             ine/base/src/Filters -I/projects/NT_Morph/engine/base/src/interfac
             e -I/projects/NT_Morph/engine/base/src/geometry/ESP -I/projects/NT
             _Morph/engine/base/src/EngineInterfaceToPlatoSubproblemLibrary -I/
             projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Agent -I/
             projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/BoundedSu
             pportFunction -I/projects/NT_Morph/engine/base/src/PlatoSubproblem
             Library/DiscreteGlobalOptimization -I/projects/NT_Morph/engine/bas
             e/src/PlatoSubproblemLibrary/Example -I/projects/NT_Morph/engine/b
             ase/src/PlatoSubproblemLibrary/Filter -I/projects/NT_Morph/engine/
             base/src/PlatoSubproblemLibrary/Geometry -I/projects/NT_Morph/engi
             ne/base/src/PlatoSubproblemLibrary/Helper -I/projects/NT_Morph/eng
             ine/base/src/PlatoSubproblemLibrary/ParameterData -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/SpatialSearching -I/pr
             ojects/NT_Morph/engine/base/src/xtk -I/projects/NT_Morph/engine/ap
             ps/services/unittest -I/projects/NT_Morph/spack/opt/spack/linux-ub
             untu24.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.6-gwn5iwcbgotphe3hnza
             j5koyjdjuneyq/include -I/projects/NT_Morph/engine/base/src/input_g
             enerator/unittest/.. -isystem /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrz
             sqgrybn6a7oyzzwcx3fiwy/include -isystem /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/googletest-1.15.
             2-kla5xxeqbrogxx6sp4jbgv5fmgf2ram5/include -isystem /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netc
             df-c-4.9.2-e5fgq6b523qcnzx7yqouagpcxdjfmyt3/include -isystem /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11
             .4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64/include -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake
             /gcc-11.4.0/hwloc-2.11.1-6p462t5royh767yylbsucsxjcixhdnho/include 
             -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-casc
             adelake/gcc-11.4.0/openblas-0.3.28-rzrngv3xo34q3bwyn574sunnrcdvsmp
             a/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             24.04-cascadelake/gcc-11.4.0/netlib-lapack-3.12.0-lcamqvzslbzgombi
             d64fij2wsaus4263/include -isystem /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-7i6j6aupbj
             pbichycprrgckxc22fzg33/include -isystem /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-d
             l7qtixst4tzs6cuewiim7awc3lgamj5/include -isystem /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1.
             3.1-7a4jd4kjfb4ibj2jxkif5q4bhu7unejy/include -isystem /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pa
             rallel-netcdf-1.14.0-or677zq2zjpdgkfygc35rzakquqlnq56/include -isy
             stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadel
             ake/gcc-11.4.0/cgns-4.4.0-6r4qj5zny7bp3dxmzrzz336vecz5ojiv/include
              -march=skylake-avx512 -mtune=skylake-avx512  -extended-lambda -We
             xt-lambda-captures-this -arch=sm_86   -fPIC -fpermissive --expt-ex
             tended-lambda --expt-relaxed-constexpr -lgfortran -O2 -g -DNDEBUG 
             -march=skylake-avx512 -mtune=skylake-avx512 -extended-lambda -Wext
             -lambda-captures-this -arch=sm_86 -MD -MT base/src/input_generator
             /unittest/CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGenera
             torRunMetadata.cpp.o -MF CMakeFiles/PlatoXMLGenerator_UnitTester.d
             ir/__/XMLGeneratorRunMetadata.cpp.o.d -o CMakeFiles/PlatoXMLGenera
             tor_UnitTester.dir/__/XMLGeneratorRunMetadata.cpp.o -c /projects/N
             T_Morph/engine/base/src/input_generator/XMLGeneratorRunMetadata.cp
             p
  >> 1501    /projects/NT_Morph/engine/apps/services/unittest/Plato_UnitTestUti
             ls.hpp(70): error: namespace "std" has no member "setprecision"
     1502    
  >> 1503    /projects/NT_Morph/engine/apps/services/unittest/Plato_UnitTestUti
             ls.hpp(82): error: namespace "std" has no member "setprecision"
     1504    
     1505    2 errors detected in the compilation of "/projects/NT_Morph/engine
             /apps/services/unittest/Plato_Test_KokkosAlgebra.cpp".
  >> 1506    make[2]: *** [apps/services/unittest/CMakeFiles/PlatoMainUnitTeste
             r.dir/build.make:236: apps/services/unittest/CMakeFiles/PlatoMainU
             nitTester.dir/Plato_Test_KokkosAlgebra.cpp.o] Error 2
     1507    [ 51%] Building CXX object base/src/input_generator/unittest/CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorParseAssembl
             y.cpp.o
     1508    cd /projects/NT_Morph/engine/build/base/src/input_generator/unitte
             st && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascade
             lake/gcc-11.4.0/openmpi-5.0.6-hiad6hxulut3hjttiay2z444c5pwhmno/bin
             /mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LI
             B -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRU
             NE -DESP_ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DEPEN
             DENCE -DSTK_ENABLED -DUSING_OPEN_MPI -I/projects/NT_Morph/spack/op
             t/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/esp-121Lin-if72u3
             me6tbabniri5z6ah5ygr6vvdan/include -I/projects/NT_Morph/engine/app
             s -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadela
             ke/gcc-11.4.0/ipopt-3.14.5-n2elef7gvouebrulbo76xynizdxumof7/includ
             e -I/projects/NT_Morph/engine/base/src/analyze -I/projects/NT_Morp
             h/engine/base/src/optimize -I/projects/NT_Morph/engine/base/src/op
             erations -I/projects/NT_Morph/engine/base/src/tools -I/projects/NT
             _Morph/engine/base/src/proxy -I/projects/NT_Morph/engine/base/src/
             models -I/projects/NT_Morph/engine/base/src/data_layer -I/projects
             /NT_Morph/engine/base/src/input_generator -I/projects/NT_Morph/eng
             ine/base/src/Filters -I/projects/NT_Morph/engine/base/src/interfac
             e -I/projects/NT_Morph/engine/base/src/geometry/ESP -I/projects/NT
             _Morph/engine/base/src/EngineInterfaceToPlatoSubproblemLibrary -I/
             projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Agent -I/
             projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/BoundedSu
             pportFunction -I/projects/NT_Morph/engine/base/src/PlatoSubproblem
             Library/DiscreteGlobalOptimization -I/projects/NT_Morph/engine/bas
             e/src/PlatoSubproblemLibrary/Example -I/projects/NT_Morph/engine/b
             ase/src/PlatoSubproblemLibrary/Filter -I/projects/NT_Morph/engine/
             base/src/PlatoSubproblemLibrary/Geometry -I/projects/NT_Morph/engi
             ne/base/src/PlatoSubproblemLibrary/Helper -I/projects/NT_Morph/eng
             ine/base/src/PlatoSubproblemLibrary/ParameterData -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/SpatialSearching -I/pr
             ojects/NT_Morph/engine/base/src/xtk -I/projects/NT_Morph/engine/ap
             ps/services/unittest -I/projects/NT_Morph/spack/opt/spack/linux-ub
             untu24.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.6-gwn5iwcbgotphe3hnza
             j5koyjdjuneyq/include -I/projects/NT_Morph/engine/base/src/input_g
             enerator/unittest/.. -isystem /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrz
             sqgrybn6a7oyzzwcx3fiwy/include -isystem /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/googletest-1.15.
             2-kla5xxeqbrogxx6sp4jbgv5fmgf2ram5/include -isystem /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netc
             df-c-4.9.2-e5fgq6b523qcnzx7yqouagpcxdjfmyt3/include -isystem /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11
             .4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64/include -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake
             /gcc-11.4.0/hwloc-2.11.1-6p462t5royh767yylbsucsxjcixhdnho/include 
             -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-casc
             adelake/gcc-11.4.0/openblas-0.3.28-rzrngv3xo34q3bwyn574sunnrcdvsmp
             a/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             24.04-cascadelake/gcc-11.4.0/netlib-lapack-3.12.0-lcamqvzslbzgombi
             d64fij2wsaus4263/include -isystem /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-7i6j6aupbj
             pbichycprrgckxc22fzg33/include -isystem /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-d
             l7qtixst4tzs6cuewiim7awc3lgamj5/include -isystem /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1.
             3.1-7a4jd4kjfb4ibj2jxkif5q4bhu7unejy/include -isystem /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pa
             rallel-netcdf-1.14.0-or677zq2zjpdgkfygc35rzakquqlnq56/include -isy
             stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadel
             ake/gcc-11.4.0/cgns-4.4.0-6r4qj5zny7bp3dxmzrzz336vecz5ojiv/include
              -march=skylake-avx512 -mtune=skylake-avx512  -extended-lambda -We
             xt-lambda-captures-this -arch=sm_86   -fPIC -fpermissive --expt-ex
             tended-lambda --expt-relaxed-constexpr -lgfortran -O2 -g -DNDEBUG 
             -march=skylake-avx512 -mtune=skylake-avx512 -extended-lambda -Wext
             -lambda-captures-this -arch=sm_86 -MD -MT base/src/input_generator
             /unittest/CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGenera
             torParseAssembly.cpp.o -MF CMakeFiles/PlatoXMLGenerator_UnitTester
             .dir/__/XMLGeneratorParseAssembly.cpp.o.d -o CMakeFiles/PlatoXMLGe
             nerator_UnitTester.dir/__/XMLGeneratorParseAssembly.cpp.o -c /proj
             ects/NT_Morph/engine/base/src/input_generator/XMLGeneratorParseAss
             embly.cpp
     1509    [ 52%] Building CXX object base/src/input_generator/unittest/CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorParseScenari
             o.cpp.o
     1510    cd /projects/NT_Morph/engine/build/base/src/input_generator/unitte
             st && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascade
             lake/gcc-11.4.0/openmpi-5.0.6-hiad6hxulut3hjttiay2z444c5pwhmno/bin
             /mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LI
             B -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRU
             NE -DESP_ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DEPEN
             DENCE -DSTK_ENABLED -DUSING_OPEN_MPI -I/projects/NT_Morph/spack/op
             t/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/esp-121Lin-if72u3
             me6tbabniri5z6ah5ygr6vvdan/include -I/projects/NT_Morph/engine/app
             s -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadela
             ke/gcc-11.4.0/ipopt-3.14.5-n2elef7gvouebrulbo76xynizdxumof7/includ
             e -I/projects/NT_Morph/engine/base/src/analyze -I/projects/NT_Morp
             h/engine/base/src/optimize -I/projects/NT_Morph/engine/base/src/op
             erations -I/projects/NT_Morph/engine/base/src/tools -I/projects/NT
             _Morph/engine/base/src/proxy -I/projects/NT_Morph/engine/base/src/
             models -I/projects/NT_Morph/engine/base/src/data_layer -I/projects
             /NT_Morph/engine/base/src/input_generator -I/projects/NT_Morph/eng
             ine/base/src/Filters -I/projects/NT_Morph/engine/base/src/interfac
             e -I/projects/NT_Morph/engine/base/src/geometry/ESP -I/projects/NT
             _Morph/engine/base/src/EngineInterfaceToPlatoSubproblemLibrary -I/
             projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Agent -I/
             projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/BoundedSu
             pportFunction -I/projects/NT_Morph/engine/base/src/PlatoSubproblem
             Library/DiscreteGlobalOptimization -I/projects/NT_Morph/engine/bas
             e/src/PlatoSubproblemLibrary/Example -I/projects/NT_Morph/engine/b
             ase/src/PlatoSubproblemLibrary/Filter -I/projects/NT_Morph/engine/
             base/src/PlatoSubproblemLibrary/Geometry -I/projects/NT_Morph/engi
             ne/base/src/PlatoSubproblemLibrary/Helper -I/projects/NT_Morph/eng
             ine/base/src/PlatoSubproblemLibrary/ParameterData -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/SpatialSearching -I/pr
             ojects/NT_Morph/engine/base/src/xtk -I/projects/NT_Morph/engine/ap
             ps/services/unittest -I/projects/NT_Morph/spack/opt/spack/linux-ub
             untu24.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.6-gwn5iwcbgotphe3hnza
             j5koyjdjuneyq/include -I/projects/NT_Morph/engine/base/src/input_g
             enerator/unittest/.. -isystem /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrz
             sqgrybn6a7oyzzwcx3fiwy/include -isystem /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/googletest-1.15.
             2-kla5xxeqbrogxx6sp4jbgv5fmgf2ram5/include -isystem /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netc
             df-c-4.9.2-e5fgq6b523qcnzx7yqouagpcxdjfmyt3/include -isystem /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11
             .4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64/include -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake
             /gcc-11.4.0/hwloc-2.11.1-6p462t5royh767yylbsucsxjcixhdnho/include 
             -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-casc
             adelake/gcc-11.4.0/openblas-0.3.28-rzrngv3xo34q3bwyn574sunnrcdvsmp
             a/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             24.04-cascadelake/gcc-11.4.0/netlib-lapack-3.12.0-lcamqvzslbzgombi
             d64fij2wsaus4263/include -isystem /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-7i6j6aupbj
             pbichycprrgckxc22fzg33/include -isystem /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-d
             l7qtixst4tzs6cuewiim7awc3lgamj5/include -isystem /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1.
             3.1-7a4jd4kjfb4ibj2jxkif5q4bhu7unejy/include -isystem /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pa
             rallel-netcdf-1.14.0-or677zq2zjpdgkfygc35rzakquqlnq56/include -isy
             stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadel
             ake/gcc-11.4.0/cgns-4.4.0-6r4qj5zny7bp3dxmzrzz336vecz5ojiv/include
              -march=skylake-avx512 -mtune=skylake-avx512  -extended-lambda -We
             xt-lambda-captures-this -arch=sm_86   -fPIC -fpermissive --expt-ex
             tended-lambda --expt-relaxed-constexpr -lgfortran -O2 -g -DNDEBUG 
             -march=skylake-avx512 -mtune=skylake-avx512 -extended-lambda -Wext
             -lambda-captures-this -arch=sm_86 -MD -MT base/src/input_generator
             /unittest/CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGenera
             torParseScenario.cpp.o -MF CMakeFiles/PlatoXMLGenerator_UnitTester
             .dir/__/XMLGeneratorParseScenario.cpp.o.d -o CMakeFiles/PlatoXMLGe
             nerator_UnitTester.dir/__/XMLGeneratorParseScenario.cpp.o -c /proj
             ects/NT_Morph/engine/base/src/input_generator/XMLGeneratorParseSce
             nario.cpp
     1511    [ 52%] Linking CXX executable PlatoStatics
     1512    cd /projects/NT_Morph/engine/build/apps/statics && /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cmake
             -3.31.2-t3chheiyltzzgis2qnvg74es4o4fuwl7/bin/cmake -E cmake_link_s
             cript CMakeFiles/PlatoStatics.dir/link.txt --verbose=1

     ...

     1562    cd /projects/NT_Morph/engine/build/base/src/input_generator && /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-
             11.4.0/openmpi-5.0.6-hiad6hxulut3hjttiay2z444c5pwhmno/bin/mpic++ -
             DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBUILD
             _IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP_
             ENABLED -DKOKKOS_DEPENDENCE -DSTK_ENABLED -DUSING_OPEN_MPI -I/proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11
             .4.0/esp-121Lin-if72u3me6tbabniri5z6ah5ygr6vvdan/include -I/projec
             ts/NT_Morph/engine/apps -I/projects/NT_Morph/spack/opt/spack/linux
             -ubuntu24.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-n2elef7gvouebrulb
             o76xynizdxumof7/include -I/projects/NT_Morph/engine/base/src/analy
             ze -I/projects/NT_Morph/engine/base/src/optimize -I/projects/NT_Mo
             rph/engine/base/src/operations -I/projects/NT_Morph/engine/base/sr
             c/tools -I/projects/NT_Morph/engine/base/src/proxy -I/projects/NT_
             Morph/engine/base/src/models -I/projects/NT_Morph/engine/base/src/
             data_layer -I/projects/NT_Morph/engine/base/src/input_generator -I
             /projects/NT_Morph/engine/base/src/Filters -I/projects/NT_Morph/en
             gine/base/src/interface -I/projects/NT_Morph/engine/base/src/geome
             try/ESP -I/projects/NT_Morph/engine/base/src/EngineInterfaceToPlat
             oSubproblemLibrary -I/projects/NT_Morph/engine/base/src/PlatoSubpr
             oblemLibrary/Agent -I/projects/NT_Morph/engine/base/src/PlatoSubpr
             oblemLibrary/BoundedSupportFunction -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/DiscreteGlobalOptimization -I/projec
             ts/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Example -I/proj
             ects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Filter -I/pro
             jects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Geometry -I/
             projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Helper -I
             /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Paramete
             rData -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/
             SpatialSearching -I/projects/NT_Morph/engine/base/src/xtk -I/proje
             cts/NT_Morph/engine/apps/services/unittest -I/projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/jsoncpp-1.9
             .6-gwn5iwcbgotphe3hnzaj5koyjdjuneyq/include -isystem /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/include -isystem /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-
             11.4.0/netcdf-c-4.9.2-e5fgq6b523qcnzx7yqouagpcxdjfmyt3/include -is
             ystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascade
             lake/gcc-11.4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64/incl
             ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-
             cascadelake/gcc-11.4.0/hwloc-2.11.1-6p462t5royh767yylbsucsxjcixhdn
             ho/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u24.04-cascadelake/gcc-11.4.0/openblas-0.3.28-rzrngv3xo34q3bwyn574
             sunnrcdvsmpa/include -isystem /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu24.04-cascadelake/gcc-11.4.0/netlib-lapack-3.12.0-lcamq
             vzslbzgombid64fij2wsaus4263/include -isystem /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0
             -7i6j6aupbjpbichycprrgckxc22fzg33/include -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parme
             tis-4.0.3-dl7qtixst4tzs6cuewiim7awc3lgamj5/include -isystem /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.
             4.0/zlib-1.3.1-7a4jd4kjfb4ibj2jxkif5q4bhu7unejy/include -isystem /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-11.4.0/parallel-netcdf-1.14.0-or677zq2zjpdgkfygc35rzakquqlnq56/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.
             04-cascadelake/gcc-11.4.0/cgns-4.4.0-6r4qj5zny7bp3dxmzrzz336vecz5o
             jiv/include -march=skylake-avx512 -mtune=skylake-avx512  -extended
             -lambda -Wext-lambda-captures-this -arch=sm_86   -fPIC -fpermissiv
             e --expt-extended-lambda --expt-relaxed-constexpr -lgfortran -O2 -
             g -DNDEBUG -march=skylake-avx512 -mtune=skylake-avx512 -extended-l
             ambda -Wext-lambda-captures-this -arch=sm_86 -MD -MT base/src/inpu
             t_generator/CMakeFiles/XMLGenerator.dir/XMLGeneratorLaunchScriptUt
             ilities.cpp.o -MF CMakeFiles/XMLGenerator.dir/XMLGeneratorLaunchSc
             riptUtilities.cpp.o.d -o CMakeFiles/XMLGenerator.dir/XMLGeneratorL
             aunchScriptUtilities.cpp.o -c /projects/NT_Morph/engine/base/src/i
             nput_generator/XMLGeneratorLaunchScriptUtilities.cpp
     1563    [ 55%] Building CXX object base/src/input_generator/unittest/CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorServiceUtili
             ties.cpp.o
     1564    cd /projects/NT_Morph/engine/build/base/src/input_generator/unitte
             st && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascade
             lake/gcc-11.4.0/openmpi-5.0.6-hiad6hxulut3hjttiay2z444c5pwhmno/bin
             /mpic++ -DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LI
             B -DBUILD_IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRU
             NE -DESP_ENABLED -DGTEST_LINKED_AS_SHARED_LIBRARY=1 -DKOKKOS_DEPEN
             DENCE -DSTK_ENABLED -DUSING_OPEN_MPI -I/projects/NT_Morph/spack/op
             t/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/esp-121Lin-if72u3
             me6tbabniri5z6ah5ygr6vvdan/include -I/projects/NT_Morph/engine/app
             s -I/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadela
             ke/gcc-11.4.0/ipopt-3.14.5-n2elef7gvouebrulbo76xynizdxumof7/includ
             e -I/projects/NT_Morph/engine/base/src/analyze -I/projects/NT_Morp
             h/engine/base/src/optimize -I/projects/NT_Morph/engine/base/src/op
             erations -I/projects/NT_Morph/engine/base/src/tools -I/projects/NT
             _Morph/engine/base/src/proxy -I/projects/NT_Morph/engine/base/src/
             models -I/projects/NT_Morph/engine/base/src/data_layer -I/projects
             /NT_Morph/engine/base/src/input_generator -I/projects/NT_Morph/eng
             ine/base/src/Filters -I/projects/NT_Morph/engine/base/src/interfac
             e -I/projects/NT_Morph/engine/base/src/geometry/ESP -I/projects/NT
             _Morph/engine/base/src/EngineInterfaceToPlatoSubproblemLibrary -I/
             projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Agent -I/
             projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/BoundedSu
             pportFunction -I/projects/NT_Morph/engine/base/src/PlatoSubproblem
             Library/DiscreteGlobalOptimization -I/projects/NT_Morph/engine/bas
             e/src/PlatoSubproblemLibrary/Example -I/projects/NT_Morph/engine/b
             ase/src/PlatoSubproblemLibrary/Filter -I/projects/NT_Morph/engine/
             base/src/PlatoSubproblemLibrary/Geometry -I/projects/NT_Morph/engi
             ne/base/src/PlatoSubproblemLibrary/Helper -I/projects/NT_Morph/eng
             ine/base/src/PlatoSubproblemLibrary/ParameterData -I/projects/NT_M
             orph/engine/base/src/PlatoSubproblemLibrary/SpatialSearching -I/pr
             ojects/NT_Morph/engine/base/src/xtk -I/projects/NT_Morph/engine/ap
             ps/services/unittest -I/projects/NT_Morph/spack/opt/spack/linux-ub
             untu24.04-cascadelake/gcc-11.4.0/jsoncpp-1.9.6-gwn5iwcbgotphe3hnza
             j5koyjdjuneyq/include -I/projects/NT_Morph/engine/base/src/input_g
             enerator/unittest/.. -isystem /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrz
             sqgrybn6a7oyzzwcx3fiwy/include -isystem /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/googletest-1.15.
             2-kla5xxeqbrogxx6sp4jbgv5fmgf2ram5/include -isystem /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netc
             df-c-4.9.2-e5fgq6b523qcnzx7yqouagpcxdjfmyt3/include -isystem /proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11
             .4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64/include -isyste
             m /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake
             /gcc-11.4.0/hwloc-2.11.1-6p462t5royh767yylbsucsxjcixhdnho/include 
             -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-casc
             adelake/gcc-11.4.0/openblas-0.3.28-rzrngv3xo34q3bwyn574sunnrcdvsmp
             a/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             24.04-cascadelake/gcc-11.4.0/netlib-lapack-3.12.0-lcamqvzslbzgombi
             d64fij2wsaus4263/include -isystem /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-7i6j6aupbj
             pbichycprrgckxc22fzg33/include -isystem /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-d
             l7qtixst4tzs6cuewiim7awc3lgamj5/include -isystem /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1.
             3.1-7a4jd4kjfb4ibj2jxkif5q4bhu7unejy/include -isystem /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/pa
             rallel-netcdf-1.14.0-or677zq2zjpdgkfygc35rzakquqlnq56/include -isy
             stem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadel
             ake/gcc-11.4.0/cgns-4.4.0-6r4qj5zny7bp3dxmzrzz336vecz5ojiv/include
              -march=skylake-avx512 -mtune=skylake-avx512  -extended-lambda -We
             xt-lambda-captures-this -arch=sm_86   -fPIC -fpermissive --expt-ex
             tended-lambda --expt-relaxed-constexpr -lgfortran -O2 -g -DNDEBUG 
             -march=skylake-avx512 -mtune=skylake-avx512 -extended-lambda -Wext
             -lambda-captures-this -arch=sm_86 -MD -MT base/src/input_generator
             /unittest/CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGenera
             torServiceUtilities.cpp.o -MF CMakeFiles/PlatoXMLGenerator_UnitTes
             ter.dir/__/XMLGeneratorServiceUtilities.cpp.o.d -o CMakeFiles/Plat
             oXMLGenerator_UnitTester.dir/__/XMLGeneratorServiceUtilities.cpp.o
              -c /projects/NT_Morph/engine/base/src/input_generator/XMLGenerato
             rServiceUtilities.cpp
     1565    [ 55%] Building CXX object base/src/input_generator/CMakeFiles/XML
             Generator.dir/XMLGeneratorRunMetadata.cpp.o
     1566    cd /projects/NT_Morph/engine/build/base/src/input_generator && /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-
             11.4.0/openmpi-5.0.6-hiad6hxulut3hjttiay2z444c5pwhmno/bin/mpic++ -
             DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBUILD
             _IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP_
             ENABLED -DKOKKOS_DEPENDENCE -DSTK_ENABLED -DUSING_OPEN_MPI -I/proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11
             .4.0/esp-121Lin-if72u3me6tbabniri5z6ah5ygr6vvdan/include -I/projec
             ts/NT_Morph/engine/apps -I/projects/NT_Morph/spack/opt/spack/linux
             -ubuntu24.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-n2elef7gvouebrulb
             o76xynizdxumof7/include -I/projects/NT_Morph/engine/base/src/analy
             ze -I/projects/NT_Morph/engine/base/src/optimize -I/projects/NT_Mo
             rph/engine/base/src/operations -I/projects/NT_Morph/engine/base/sr
             c/tools -I/projects/NT_Morph/engine/base/src/proxy -I/projects/NT_
             Morph/engine/base/src/models -I/projects/NT_Morph/engine/base/src/
             data_layer -I/projects/NT_Morph/engine/base/src/input_generator -I
             /projects/NT_Morph/engine/base/src/Filters -I/projects/NT_Morph/en
             gine/base/src/interface -I/projects/NT_Morph/engine/base/src/geome
             try/ESP -I/projects/NT_Morph/engine/base/src/EngineInterfaceToPlat
             oSubproblemLibrary -I/projects/NT_Morph/engine/base/src/PlatoSubpr
             oblemLibrary/Agent -I/projects/NT_Morph/engine/base/src/PlatoSubpr
             oblemLibrary/BoundedSupportFunction -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/DiscreteGlobalOptimization -I/projec
             ts/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Example -I/proj
             ects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Filter -I/pro
             jects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Geometry -I/
             projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Helper -I
             /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Paramete
             rData -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/
             SpatialSearching -I/projects/NT_Morph/engine/base/src/xtk -I/proje
             cts/NT_Morph/engine/apps/services/unittest -I/projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/jsoncpp-1.9
             .6-gwn5iwcbgotphe3hnzaj5koyjdjuneyq/include -isystem /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/include -isystem /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-
             11.4.0/netcdf-c-4.9.2-e5fgq6b523qcnzx7yqouagpcxdjfmyt3/include -is
             ystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascade
             lake/gcc-11.4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64/incl
             ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-
             cascadelake/gcc-11.4.0/hwloc-2.11.1-6p462t5royh767yylbsucsxjcixhdn
             ho/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u24.04-cascadelake/gcc-11.4.0/openblas-0.3.28-rzrngv3xo34q3bwyn574
             sunnrcdvsmpa/include -isystem /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu24.04-cascadelake/gcc-11.4.0/netlib-lapack-3.12.0-lcamq
             vzslbzgombid64fij2wsaus4263/include -isystem /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0
             -7i6j6aupbjpbichycprrgckxc22fzg33/include -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parme
             tis-4.0.3-dl7qtixst4tzs6cuewiim7awc3lgamj5/include -isystem /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.
             4.0/zlib-1.3.1-7a4jd4kjfb4ibj2jxkif5q4bhu7unejy/include -isystem /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-11.4.0/parallel-netcdf-1.14.0-or677zq2zjpdgkfygc35rzakquqlnq56/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.
             04-cascadelake/gcc-11.4.0/cgns-4.4.0-6r4qj5zny7bp3dxmzrzz336vecz5o
             jiv/include -march=skylake-avx512 -mtune=skylake-avx512  -extended
             -lambda -Wext-lambda-captures-this -arch=sm_86   -fPIC -fpermissiv
             e --expt-extended-lambda --expt-relaxed-constexpr -lgfortran -O2 -
             g -DNDEBUG -march=skylake-avx512 -mtune=skylake-avx512 -extended-l
             ambda -Wext-lambda-captures-this -arch=sm_86 -MD -MT base/src/inpu
             t_generator/CMakeFiles/XMLGenerator.dir/XMLGeneratorRunMetadata.cp
             p.o -MF CMakeFiles/XMLGenerator.dir/XMLGeneratorRunMetadata.cpp.o.
             d -o CMakeFiles/XMLGenerator.dir/XMLGeneratorRunMetadata.cpp.o -c 
             /projects/NT_Morph/engine/base/src/input_generator/XMLGeneratorRun
             Metadata.cpp
     1567    make[2]: Leaving directory '/projects/NT_Morph/engine/build'
  >> 1568    make[1]: *** [CMakeFiles/Makefile2:2854: apps/services/unittest/CM
             akeFiles/PlatoMainUnitTester.dir/all] Error 2
     1569    make[1]: *** Waiting for unfinished jobs....
     1570    [ 55%] Building CXX object base/src/input_generator/CMakeFiles/XML
             Generator.dir/XMLGeneratorUtilities.cpp.o
     1571    cd /projects/NT_Morph/engine/build/base/src/input_generator && /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-
             11.4.0/openmpi-5.0.6-hiad6hxulut3hjttiay2z444c5pwhmno/bin/mpic++ -
             DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBUILD
             _IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP_
             ENABLED -DKOKKOS_DEPENDENCE -DSTK_ENABLED -DUSING_OPEN_MPI -I/proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11
             .4.0/esp-121Lin-if72u3me6tbabniri5z6ah5ygr6vvdan/include -I/projec
             ts/NT_Morph/engine/apps -I/projects/NT_Morph/spack/opt/spack/linux
             -ubuntu24.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-n2elef7gvouebrulb
             o76xynizdxumof7/include -I/projects/NT_Morph/engine/base/src/analy
             ze -I/projects/NT_Morph/engine/base/src/optimize -I/projects/NT_Mo
             rph/engine/base/src/operations -I/projects/NT_Morph/engine/base/sr
             c/tools -I/projects/NT_Morph/engine/base/src/proxy -I/projects/NT_
             Morph/engine/base/src/models -I/projects/NT_Morph/engine/base/src/
             data_layer -I/projects/NT_Morph/engine/base/src/input_generator -I
             /projects/NT_Morph/engine/base/src/Filters -I/projects/NT_Morph/en
             gine/base/src/interface -I/projects/NT_Morph/engine/base/src/geome
             try/ESP -I/projects/NT_Morph/engine/base/src/EngineInterfaceToPlat
             oSubproblemLibrary -I/projects/NT_Morph/engine/base/src/PlatoSubpr
             oblemLibrary/Agent -I/projects/NT_Morph/engine/base/src/PlatoSubpr
             oblemLibrary/BoundedSupportFunction -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/DiscreteGlobalOptimization -I/projec
             ts/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Example -I/proj
             ects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Filter -I/pro
             jects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Geometry -I/
             projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Helper -I
             /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Paramete
             rData -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/
             SpatialSearching -I/projects/NT_Morph/engine/base/src/xtk -I/proje
             cts/NT_Morph/engine/apps/services/unittest -I/projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/jsoncpp-1.9
             .6-gwn5iwcbgotphe3hnzaj5koyjdjuneyq/include -isystem /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/include -isystem /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-
             11.4.0/netcdf-c-4.9.2-e5fgq6b523qcnzx7yqouagpcxdjfmyt3/include -is
             ystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascade
             lake/gcc-11.4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64/incl
             ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-
             cascadelake/gcc-11.4.0/hwloc-2.11.1-6p462t5royh767yylbsucsxjcixhdn
             ho/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u24.04-cascadelake/gcc-11.4.0/openblas-0.3.28-rzrngv3xo34q3bwyn574
             sunnrcdvsmpa/include -isystem /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu24.04-cascadelake/gcc-11.4.0/netlib-lapack-3.12.0-lcamq
             vzslbzgombid64fij2wsaus4263/include -isystem /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0
             -7i6j6aupbjpbichycprrgckxc22fzg33/include -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parme
             tis-4.0.3-dl7qtixst4tzs6cuewiim7awc3lgamj5/include -isystem /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.
             4.0/zlib-1.3.1-7a4jd4kjfb4ibj2jxkif5q4bhu7unejy/include -isystem /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-11.4.0/parallel-netcdf-1.14.0-or677zq2zjpdgkfygc35rzakquqlnq56/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.
             04-cascadelake/gcc-11.4.0/cgns-4.4.0-6r4qj5zny7bp3dxmzrzz336vecz5o
             jiv/include -march=skylake-avx512 -mtune=skylake-avx512  -extended
             -lambda -Wext-lambda-captures-this -arch=sm_86   -fPIC -fpermissiv
             e --expt-extended-lambda --expt-relaxed-constexpr -lgfortran -O2 -
             g -DNDEBUG -march=skylake-avx512 -mtune=skylake-avx512 -extended-l
             ambda -Wext-lambda-captures-this -arch=sm_86 -MD -MT base/src/inpu
             t_generator/CMakeFiles/XMLGenerator.dir/XMLGeneratorUtilities.cpp.
             o -MF CMakeFiles/XMLGenerator.dir/XMLGeneratorUtilities.cpp.o.d -o
              CMakeFiles/XMLGenerator.dir/XMLGeneratorUtilities.cpp.o -c /proje
             cts/NT_Morph/engine/base/src/input_generator/XMLGeneratorUtilities
             .cpp
     1572    [ 55%] Building CXX object base/src/input_generator/CMakeFiles/XML
             Generator.dir/XMLGeneratorParseRun.cpp.o
     1573    cd /projects/NT_Morph/engine/build/base/src/input_generator && /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-
             11.4.0/openmpi-5.0.6-hiad6hxulut3hjttiay2z444c5pwhmno/bin/mpic++ -
             DBOOST_SERIALIZATION_DYN_LINK -DBOOST_SERIALIZATION_NO_LIB -DBUILD
             _IN_SIERRA -DENABLE_IPOPT_FOR_MMA_SUBPROBLEM -DENABLE_PRUNE -DESP_
             ENABLED -DKOKKOS_DEPENDENCE -DSTK_ENABLED -DUSING_OPEN_MPI -I/proj
             ects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11
             .4.0/esp-121Lin-if72u3me6tbabniri5z6ah5ygr6vvdan/include -I/projec
             ts/NT_Morph/engine/apps -I/projects/NT_Morph/spack/opt/spack/linux
             -ubuntu24.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-n2elef7gvouebrulb
             o76xynizdxumof7/include -I/projects/NT_Morph/engine/base/src/analy
             ze -I/projects/NT_Morph/engine/base/src/optimize -I/projects/NT_Mo
             rph/engine/base/src/operations -I/projects/NT_Morph/engine/base/sr
             c/tools -I/projects/NT_Morph/engine/base/src/proxy -I/projects/NT_
             Morph/engine/base/src/models -I/projects/NT_Morph/engine/base/src/
             data_layer -I/projects/NT_Morph/engine/base/src/input_generator -I
             /projects/NT_Morph/engine/base/src/Filters -I/projects/NT_Morph/en
             gine/base/src/interface -I/projects/NT_Morph/engine/base/src/geome
             try/ESP -I/projects/NT_Morph/engine/base/src/EngineInterfaceToPlat
             oSubproblemLibrary -I/projects/NT_Morph/engine/base/src/PlatoSubpr
             oblemLibrary/Agent -I/projects/NT_Morph/engine/base/src/PlatoSubpr
             oblemLibrary/BoundedSupportFunction -I/projects/NT_Morph/engine/ba
             se/src/PlatoSubproblemLibrary/DiscreteGlobalOptimization -I/projec
             ts/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Example -I/proj
             ects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Filter -I/pro
             jects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Geometry -I/
             projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Helper -I
             /projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/Paramete
             rData -I/projects/NT_Morph/engine/base/src/PlatoSubproblemLibrary/
             SpatialSearching -I/projects/NT_Morph/engine/base/src/xtk -I/proje
             cts/NT_Morph/engine/apps/services/unittest -I/projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/jsoncpp-1.9
             .6-gwn5iwcbgotphe3hnzaj5koyjdjuneyq/include -isystem /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/include -isystem /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-
             11.4.0/netcdf-c-4.9.2-e5fgq6b523qcnzx7yqouagpcxdjfmyt3/include -is
             ystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascade
             lake/gcc-11.4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64/incl
             ude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-
             cascadelake/gcc-11.4.0/hwloc-2.11.1-6p462t5royh767yylbsucsxjcixhdn
             ho/include -isystem /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u24.04-cascadelake/gcc-11.4.0/openblas-0.3.28-rzrngv3xo34q3bwyn574
             sunnrcdvsmpa/include -isystem /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu24.04-cascadelake/gcc-11.4.0/netlib-lapack-3.12.0-lcamq
             vzslbzgombid64fij2wsaus4263/include -isystem /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0
             -7i6j6aupbjpbichycprrgckxc22fzg33/include -isystem /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parme
             tis-4.0.3-dl7qtixst4tzs6cuewiim7awc3lgamj5/include -isystem /proje
             cts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.
             4.0/zlib-1.3.1-7a4jd4kjfb4ibj2jxkif5q4bhu7unejy/include -isystem /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-11.4.0/parallel-netcdf-1.14.0-or677zq2zjpdgkfygc35rzakquqlnq56/i
             nclude -isystem /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.
             04-cascadelake/gcc-11.4.0/cgns-4.4.0-6r4qj5zny7bp3dxmzrzz336vecz5o
             jiv/include -march=skylake-avx512 -mtune=skylake-avx512  -extended
             -lambda -Wext-lambda-captures-this -arch=sm_86   -fPIC -fpermissiv
             e --expt-extended-lambda --expt-relaxed-constexpr -lgfortran -O2 -
             g -DNDEBUG -march=skylake-avx512 -mtune=skylake-avx512 -extended-l
             ambda -Wext-lambda-captures-this -arch=sm_86 -MD -MT base/src/inpu
             t_generator/CMakeFiles/XMLGenerator.dir/XMLGeneratorParseRun.cpp.o
              -MF CMakeFiles/XMLGenerator.dir/XMLGeneratorParseRun.cpp.o.d -o C
             MakeFiles/XMLGenerator.dir/XMLGeneratorParseRun.cpp.o -c /projects
             /NT_Morph/engine/base/src/input_generator/XMLGeneratorParseRun.cpp
     1574    [ 55%] Building CXX object base/src/input_generator/CMakeFiles/XML
             Generator.dir/XMLGeneratorPlatoXTKInputFile.cpp.o

     ...

     2095    [ 92%] Linking CXX executable PlatoXMLGenerator_UnitTester
     2096    cd /projects/NT_Morph/engine/build/base/src/input_generator/unitte
             st && /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascade
             lake/gcc-11.4.0/cmake-3.31.2-t3chheiyltzzgis2qnvg74es4o4fuwl7/bin/
             cmake -E cmake_link_script CMakeFiles/PlatoXMLGenerator_UnitTester
             .dir/link.txt --verbose=1
     2097    /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/g
             cc-11.4.0/openmpi-5.0.6-hiad6hxulut3hjttiay2z444c5pwhmno/bin/mpic+
             +  -march=skylake-avx512 -mtune=skylake-avx512  -extended-lambda -
             Wext-lambda-captures-this -arch=sm_86   -fPIC -fpermissive --expt-
             extended-lambda --expt-relaxed-constexpr -lgfortran -O2 -g -DNDEBU
             G -DKOKKOS_DEPENDENCE -march=skylake-avx512 -mtune=skylake-avx512 
             -arch=sm_86 -Wl,--dependency-file=CMakeFiles/PlatoXMLGenerator_Uni
             tTester.dir/link.d CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/
             XMLGenerator.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XML
             Generator_UnitMain.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.d
             ir/XMLGenerator_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerator_Unit
             Tester.dir/UnitTesterTools_UnitTester.cpp.o CMakeFiles/PlatoXMLGen
             erator_UnitTester.dir/Plato_Test_XMLGenerator.cpp.o CMakeFiles/Pla
             toXMLGenerator_UnitTester.dir/XMLGeneratorSrom_UnitTester.cpp.o CM
             akeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGeneratorPrune_UnitTe
             ster.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGenerato
             rLaunch_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.d
             ir/XMLGeneratorDefineFile_UnitTester.cpp.o CMakeFiles/PlatoXMLGene
             rator_UnitTester.dir/XMLGeneratorDakotaDriver_UnitTester.cpp.o CMa
             keFiles/PlatoXMLGenerator_UnitTester.dir/XMLGeneratorLaunchScript_
             UnitTester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGe
             neratorParseMetaData_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerator
             _UnitTester.dir/XMLGeneratorInterfaceFile_UnitTester.cpp.o CMakeFi
             les/PlatoXMLGenerator_UnitTester.dir/XMLGeneratorAugLagCriterion_U
             nitTester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGen
             eratorRandomInterfaceFile_UnitTester.cpp.o CMakeFiles/PlatoXMLGene
             rator_UnitTester.dir/XMLGeneratorPlatoMainInputDeckFile_UnitTester
             .cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGeneratorPla
             toMainOperationFile_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerator_
             UnitTester.dir/XMLGeneratorPlatoAnalyzeInputFile_UnitTester.cpp.o 
             CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGeneratorPlatoAnaly
             zeOperationsFile_UnitTester.cpp.o CMakeFiles/PlatoXMLGenerator_Uni
             tTester.dir/XMLGeneratorXTKInputDeck_UnitTester.cpp.o CMakeFiles/P
             latoXMLGenerator_UnitTester.dir/XMLGeneratorXTKOperationFile_UnitT
             ester.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/XMLGenerat
             orManufacturingCriteria_UnitTester.cpp.o CMakeFiles/PlatoXMLGenera
             tor_UnitTester.dir/XMLGeneratorAnalyzeInputDeckDefinitions_UnitTes
             ter.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGenera
             torProblem.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XM
             LGeneratorParseRun.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.d
             ir/__/XMLGeneratorUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_Uni
             tTester.dir/__/XMLGeneratorDataStruct.cpp.o CMakeFiles/PlatoXMLGen
             erator_UnitTester.dir/__/XMLGeneratorParseBlock.cpp.o CMakeFiles/P
             latoXMLGenerator_UnitTester.dir/__/XMLGeneratorParseLoads.cpp.o CM
             akeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorParseOutp
             ut.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGenerat
             orRunMetadata.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__
             /XMLGeneratorParseAssembly.cpp.o CMakeFiles/PlatoXMLGenerator_Unit
             Tester.dir/__/XMLGeneratorParseScenario.cpp.o CMakeFiles/PlatoXMLG
             enerator_UnitTester.dir/__/XMLGeneratorParseServices.cpp.o CMakeFi
             les/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorParseMaterial.
             cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorP
             arseCriteria.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/
             XMLGeneratorOutputMetadata.cpp.o CMakeFiles/PlatoXMLGenerator_Unit
             Tester.dir/__/XMLGeneratorParseObjective.cpp.o CMakeFiles/PlatoXML
             Generator_UnitTester.dir/__/XMLGeneratorOutputUtilities.cpp.o CMak
             eFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorStagesUtili
             ties.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGener
             atorParserUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.
             dir/__/XMLGeneratorParseConstraint.cpp.o CMakeFiles/PlatoXMLGenera
             tor_UnitTester.dir/__/XMLGeneratorServiceMetadata.cpp.o CMakeFiles
             /PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorProblemUtilities.
             cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorS
             erviceUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/
             __/XMLGeneratorParseUncertainty.cpp.o CMakeFiles/PlatoXMLGenerator
             _UnitTester.dir/__/XMLGeneratorScenarioMetadata.cpp.o CMakeFiles/P
             latoXMLGenerator_UnitTester.dir/__/XMLGeneratorPlatoXTKInputFile.c
             pp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorCo
             nstraintMetadata.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir
             /__/XMLGeneratorSharedDataUtilities.cpp.o CMakeFiles/PlatoXMLGener
             ator_UnitTester.dir/__/XMLGeneratorPerformersUtilities.cpp.o CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorUncertaintyM
             etadata.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGe
             neratorDefinesFileUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_Uni
             tTester.dir/__/XMLGeneratorPlatoXTKOperationFile.cpp.o CMakeFiles/
             PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorPlatoAnalyzeUtilit
             ies.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGenera
             torLaunchUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.d
             ir/__/XMLGeneratorInterfaceFileUtilities.cpp.o CMakeFiles/PlatoXML
             Generator_UnitTester.dir/__/XMLGeneratorGradBasedOptimizerOptions.
             cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorS
             tagesOperationsUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTe
             ster.dir/__/XMLGeneratorMaterialFunctionInterface.cpp.o CMakeFiles
             /PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorPlatoESPInputFile
             Utilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XML
             GeneratorPlatoMainInputFileUtilities.cpp.o CMakeFiles/PlatoXMLGene
             rator_UnitTester.dir/__/XMLGeneratorParseOptimizationParameters.cp
             p.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorAna
             lyzeLoadFunctionInterface.cpp.o CMakeFiles/PlatoXMLGenerator_UnitT
             ester.dir/__/XMLGeneratorRandomInterfaceFileUtilities.cpp.o CMakeF
             iles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorAnalyzeMateri
             alModelUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir
             /__/XMLGeneratorOptimizationParametersMetadata.cpp.o CMakeFiles/Pl
             atoXMLGenerator_UnitTester.dir/__/XMLGeneratorPlatoESPOperationsFi
             leUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/X
             MLGeneratorPlatoMainOperationFileUtilities.cpp.o CMakeFiles/PlatoX
             MLGenerator_UnitTester.dir/__/XMLGeneratorParseEssentialBoundaryCo
             ndition.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGe
             neratorAnalyzeLoadTagFunctionInterface.cpp.o CMakeFiles/PlatoXMLGe
             nerator_UnitTester.dir/__/XMLGeneratorParseMethodInputOptionsUtili
             ties.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGener
             atorPlatoAnalyzeOperationsFileUtilities.cpp.o CMakeFiles/PlatoXMLG
             enerator_UnitTester.dir/__/XMLGeneratorLaunchScriptUtilities.cpp.o
              CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/XMLGeneratorPlatoM
             ainConstraintValueOperationInterface.cpp.o CMakeFiles/PlatoXMLGene
             rator_UnitTester.dir/__/XMLGeneratorPlatoMainConstraintGradientOpe
             rationInterface.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/
             __/metadata/XMLGeneratorLinearSolverMetadata.cpp.o CMakeFiles/Plat
             oXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorInverseProblem
             .cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLG
             eneratorSupportedCriteria.cpp.o CMakeFiles/PlatoXMLGenerator_UnitT
             ester.dir/__/analyze/XMLGeneratorFactoryCriterion.cpp.o CMakeFiles
             /PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorCriterion
             EvaluatorEnsemble.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.di
             r/__/analyze/XMLGeneratorCriterionEvaluatorObjective.cpp.o CMakeFi
             les/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorCriter
             ionEvaluatorConstraint.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTest
             er.dir/__/analyze/XMLGeneratorCriterionEvaluatorMultiScenarios.cpp
             .o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGener
             atorCriterionEvaluatorSingleConstraint.cpp.o CMakeFiles/PlatoXMLGe
             nerator_UnitTester.dir/__/analyze/XMLGeneratorCriterionEvaluatorWe
             ightedSumObjective.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.d
             ir/__/analyze/XMLGeneratorCriterionBase.cpp.o CMakeFiles/PlatoXMLG
             enerator_UnitTester.dir/__/analyze/XMLGeneratorCriterionMass.cpp.o
              CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenerat
             orCriterionPnorm.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir
             /__/analyze/XMLGeneratorCriterionVolume.cpp.o CMakeFiles/PlatoXMLG
             enerator_UnitTester.dir/__/analyze/XMLGeneratorCriterionInverse.cp
             p.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGene
             ratorCriterionUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTes
             ter.dir/__/analyze/XMLGeneratorCriterionStateMisfit.cpp.o CMakeFil
             es/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorCriteri
             onDisplacement.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/_
             _/analyze/XMLGeneratorCriterionStateResponse.cpp.o CMakeFiles/Plat
             oXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorCriterionVolum
             eAverage.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/anal
             yze/XMLGeneratorCriterionScalarFunction.cpp.o CMakeFiles/PlatoXMLG
             enerator_UnitTester.dir/__/analyze/XMLGeneratorCriterionMassProper
             ties.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/
             XMLGeneratorCriterionLocalConstraint.cpp.o CMakeFiles/PlatoXMLGene
             rator_UnitTester.dir/__/analyze/XMLGeneratorCriterionSharpnessCont
             rol.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/X
             MLGeneratorCriterionPowerSurfaceDensity.cpp.o CMakeFiles/PlatoXMLG
             enerator_UnitTester.dir/__/analyze/XMLGeneratorCriterionElasticEne
             rgyPotential.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/
             analyze/XMLGeneratorCriterionLocalOverhangAngleControl.cpp.o CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorCrit
             erionGlobalOverhangAngleControl.cpp.o CMakeFiles/PlatoXMLGenerator
             _UnitTester.dir/__/analyze/XMLGeneratorCriterionThermoMechanicalCo
             mpliance.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/anal
             yze/XMLGeneratorCriterionTwoPhasePowerSurfaceDensity.cpp.o CMakeFi
             les/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorCriter
             ionStressConstraintMassMinimization.cpp.o CMakeFiles/PlatoXMLGener
             ator_UnitTester.dir/__/analyze/XMLGeneratorSupportedMaterials.cpp.
             o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenera
             torFactoryMaterialModel.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTes
             ter.dir/__/analyze/XMLGeneratorMaterialBase.cpp.o CMakeFiles/Plato
             XMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorMaterialIsotrop
             icThermal.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/ana
             lyze/XMLGeneratorMaterialIsotropicElastic.cpp.o CMakeFiles/PlatoXM
             LGenerator_UnitTester.dir/__/analyze/XMLGeneratorMaterialOrthotrop
             icElastic.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/ana
             lyze/XMLGeneratorMaterialIsotropicElectrical.cpp.o CMakeFiles/Plat
             oXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorMaterialIsotro
             picHyperElastic.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/
             __/analyze/XMLGeneratorMaterialIsotropicThermoElastic.cpp.o CMakeF
             iles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorMater
             ialIsotropicElectroThermal.cpp.o CMakeFiles/PlatoXMLGenerator_Unit
             Tester.dir/__/analyze/XMLGeneratorMaterialTwoPhaseIsotropicThermal
             .cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLG
             eneratorMaterialIsotropicThermoHyperElastic.cpp.o CMakeFiles/Plato
             XMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorMaterialTwoPhas
             eIsotropicElectrical.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester
             .dir/__/analyze/XMLGeneratorMaterialTwoPhaseIsotropicElectroTherma
             l.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XML
             GeneratorSupportedProcedures.cpp.o CMakeFiles/PlatoXMLGenerator_Un
             itTester.dir/__/analyze/XMLGeneratorFactoryResidual.cpp.o CMakeFil
             es/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorResidua
             lBase.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze
             /XMLGeneratorResidualMonolithic.cpp.o CMakeFiles/PlatoXMLGenerator
             _UnitTester.dir/__/analyze/XMLGeneratorResidualElectroThermal.cpp.
             o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenera
             torResidualLinearThermoMechanical.cpp.o CMakeFiles/PlatoXMLGenerat
             or_UnitTester.dir/__/analyze/XMLGeneratorResidualNonlinearThermoMe
             chanical.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/anal
             yze/XMLGeneratorSupportedNeumannBoundaryConditions.cpp.o CMakeFile
             s/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorFactoryN
             eumannBCs.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/ana
             lyze/XMLGeneratorNeumannScalarValued.cpp.o CMakeFiles/PlatoXMLGene
             rator_UnitTester.dir/__/analyze/XMLGeneratorNeumannVectorValued.cp
             p.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGene
             ratorNeumannThermalRadiation.cpp.o CMakeFiles/PlatoXMLGenerator_Un
             itTester.dir/__/analyze/XMLGeneratorNeumannConvectiveThermalFlux.c
             pp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGen
             eratorNeumannInterfaceAnalyze.cpp.o CMakeFiles/PlatoXMLGenerator_U
             nitTester.dir/__/analyze/XMLGeneratorSupportedDirichletBoundaryCon
             ditions.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analy
             ze/XMLGeneratorFactoryDirichletBCs.cpp.o CMakeFiles/PlatoXMLGenera
             tor_UnitTester.dir/__/analyze/XMLGeneratorDirichletBase.cpp.o CMak
             eFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorDir
             ichletFixedValue.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir
             /__/analyze/XMLGeneratorDirichletTimeFunction.cpp.o CMakeFiles/Pla
             toXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorDirichletInte
             rfaceAnalyze.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/
             analyze/XMLGeneratorSupportedVolumeForces.cpp.o CMakeFiles/PlatoXM
             LGenerator_UnitTester.dir/__/analyze/XMLGeneratorFactoryVolumeForc
             e.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XML
             GeneratorVolumeForceBase.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTe
             ster.dir/__/analyze/XMLGeneratorVolumeForceJouleHeating.cpp.o CMak
             eFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorVol
             umeForceCurrentSource.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTeste
             r.dir/__/analyze/XMLGeneratorVolumeForceTwoPhaseCurrentSource.cpp.
             o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGenera
             torSupportedVolumeForceEvaluators.cpp.o CMakeFiles/PlatoXMLGenerat
             or_UnitTester.dir/__/analyze/XMLGeneratorVolumeForceEvaluatorBase.
             cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGe
             neratorVolumeForceEvaluatorAnalyze.cpp.o CMakeFiles/PlatoXMLGenera
             tor_UnitTester.dir/__/analyze/XMLGeneratorVolumeForceEvaluatorBody
             Loads.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze
             /XMLGeneratorVolumeForceEvaluatorHeatSources.cpp.o CMakeFiles/Plat
             oXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorVolumeForceEva
             luatorWeightedSum.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.di
             r/__/analyze/XMLGeneratorSupportedOutputQoIs.cpp.o CMakeFiles/Plat
             oXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorSimulatorBase.
             cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGe
             neratorSimulatorAnalyze.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTes
             ter.dir/__/analyze/XMLGeneratorFactorySolver.cpp.o CMakeFiles/Plat
             oXMLGenerator_UnitTester.dir/__/analyze/XMLGeneratorSolverBase.cpp
             .o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/analyze/XMLGener
             atorSolverNewtonRaphson.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTes
             ter.dir/__/analyze/XMLGeneratorConcentratedLoad.cpp.o CMakeFiles/P
             latoXMLGenerator_UnitTester.dir/__/parser/XMLGeneratorMetaData.cpp
             .o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/parser/XMLGenera
             torReadMetaData.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/
             __/parser/XMLGeneratorParsePrune.cpp.o CMakeFiles/PlatoXMLGenerato
             r_UnitTester.dir/__/parser/XMLGeneratorParseLimits.cpp.o CMakeFile
             s/PlatoXMLGenerator_UnitTester.dir/__/parser/XMLGeneratorParseWrit
             eVars.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/parser/
             XMLGeneratorParseVariables.cpp.o CMakeFiles/PlatoXMLGenerator_Unit
             Tester.dir/__/parser/XMLGeneratorParseLinearSolver.cpp.o CMakeFile
             s/PlatoXMLGenerator_UnitTester.dir/__/parser/XMLGeneratorParseNewt
             onRaphson.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/sol
             ver/XMLGeneratorLinearEquationSolver.cpp.o CMakeFiles/PlatoXMLGene
             rator_UnitTester.dir/__/solver/XMLGeneratorSupportedTpetraOptions.
             cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/solver/XMLGen
             eratorLinearEquationSolverAmgX.cpp.o CMakeFiles/PlatoXMLGenerator_
             UnitTester.dir/__/solver/XMLGeneratorLinearEquationSolverTacho.cpp
             .o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/solver/XMLGenera
             torLinearEquationSolverTpetra.cpp.o CMakeFiles/PlatoXMLGenerator_U
             nitTester.dir/__/dakota/XMLGeneratorDakotaProblem.cpp.o CMakeFiles
             /PlatoXMLGenerator_UnitTester.dir/__/dakota/XMLGeneratorDakotaUtil
             ities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/dakota/
             XMLGeneratorDakotaMethodBase.cpp.o CMakeFiles/PlatoXMLGenerator_Un
             itTester.dir/__/dakota/XMLGeneratorDakotaMethodMDPS.cpp.o CMakeFil
             es/PlatoXMLGenerator_UnitTester.dir/__/dakota/XMLGeneratorDakotaMe
             thodMOGA.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/dako
             ta/XMLGeneratorDakotaMethodSBGO.cpp.o CMakeFiles/PlatoXMLGenerator
             _UnitTester.dir/__/dakota/XMLGeneratorDakotaProcedureBase.cpp.o CM
             akeFiles/PlatoXMLGenerator_UnitTester.dir/__/dakota/XMLGeneratorDa
             kotaMethodSampling.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.d
             ir/__/dakota/XMLGeneratorFactoryDakotaProcedure.cpp.o CMakeFiles/P
             latoXMLGenerator_UnitTester.dir/__/dakota/XMLGeneratorDakotaProced
             ureSurrogateBasedGlobalOptimization.cpp.o CMakeFiles/PlatoXMLGener
             ator_UnitTester.dir/__/dakota/XMLGeneratorDakotaProcedureDesignExp
             eriments.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.dir/__/dako
             ta/XMLGeneratorDakotaProcedureMultiDimParamStudy.cpp.o CMakeFiles/
             PlatoXMLGenerator_UnitTester.dir/__/dakota/XMLGeneratorDakotaInter
             faceFileUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTester.di
             r/__/dakota/XMLGeneratorDakotaDriverInputFileUtilities.cpp.o CMake
             Files/PlatoXMLGenerator_UnitTester.dir/__/utilities/XMLGeneratorDe
             faultOperationsUtilities.cpp.o CMakeFiles/PlatoXMLGenerator_UnitTe
             ster.dir/XMLGeneratorJasonCpp_UnitTester.cpp.o -o PlatoXMLGenerato
             r_UnitTester  -Wl,-rpath,/projects/NT_Morph/spack/opt/spack/linux-
             ubuntu24.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-n2elef7gvouebrulbo
             76xynizdxumof7/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu
             24.04-cascadelake/gcc-11.4.0/googletest-1.15.2-kla5xxeqbrogxx6sp4j
             bgv5fmgf2ram5/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu2
             4.04-cascadelake/gcc-11.4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adt
             hbubb64/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3
             fiwy/lib:/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-casc
             adelake/gcc-11.4.0/zlib-1.3.1-7a4jd4kjfb4ibj2jxkif5q4bhu7unejy/lib
             :/projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/
             gcc-11.4.0/cgns-4.4.0-6r4qj5zny7bp3dxmzrzz336vecz5ojiv/lib:/projec
             ts/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4
             .0/parmetis-4.0.3-dl7qtixst4tzs6cuewiim7awc3lgamj5/lib:/projects/N
             T_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/m
             etis-5.1.0-7i6j6aupbjpbichycprrgckxc22fzg33/lib:/projects/NT_Morph
             /spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel
             -netcdf-1.14.0-or677zq2zjpdgkfygc35rzakquqlnq56/lib:/projects/NT_M
             orph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netc
             df-c-4.9.2-e5fgq6b523qcnzx7yqouagpcxdjfmyt3/lib:/projects/NT_Morph
             /spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netlib-l
             apack-3.12.0-lcamqvzslbzgombid64fij2wsaus4263/lib:/projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/openbl
             as-0.3.28-rzrngv3xo34q3bwyn574sunnrcdvsmpa/lib:/projects/NT_Morph/
             spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/hwloc-2.1
             1.1-6p462t5royh767yylbsucsxjcixhdnho/lib::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             ::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::::
             :::::::::::::::::::::::::::::::::::::::::::: /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ipopt-3.14.
             5-n2elef7gvouebrulbo76xynizdxumof7/lib/libipopt.so ../../tools/lib
             PlatoParser.a ../../tools/libPlatoExceptions.a ../../tools/libPlat
             oConsole.a ../../analyze/libPlatoAnalyze.a ../../data_layer/libPla
             toDataLayer.a ../../Filters/libPlatoFilters.a ../../interface/libP
             latoInterface.a ../../models/libPlatoPenaltyModels.a ../../optimiz
             e/libPlatoOptimizer.a ../../proxy/libPlatoProxy.a ../../PlatoSubpr
             oblemLibrary/Agent/libPlatoPSLAgent.a ../../PlatoSubproblemLibrary
             Interface/libPlatoPlatoKernelLibraryInterface.a ../../PlatoSubprob
             lemLibrary/SpatialSearching/libPlatoPSLSpatialSearching.a ../../Pl
             atoSubproblemLibrary/AbstractInterface/libPlatoPSLAbstractInterfac
             e.a ../../PlatoSubproblemLibrary/BoundedSupportFunction/libPlatoPS
             LBoundedSupportFunction.a ../../PlatoSubproblemLibrary/DiscreteGlo
             balOptimization/libPlatoPSLDiscreteGlobalOptimization.a ../../Plat
             oSubproblemLibrary/Example/libPlatoPSLExample.a ../../PlatoSubprob
             lemLibrary/Filter/libPlatoPSLFilter.a ../../PlatoSubproblemLibrary
             /Geometry/libPlatoPSLGeometry.a ../../PlatoSubproblemLibrary/Helpe
             r/libPlatoPSLHelper.a ../../PlatoSubproblemLibrary/ParameterData/l
             ibPlatoPSLParameterData.a ../../tools/libPlatoParser.a -L/projects
             /NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0
             /jsoncpp-1.9.6-gwn5iwcbgotphe3hnzaj5koyjdjuneyq/lib -ljsoncpp /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-1
             1.4.0/googletest-1.15.2-kla5xxeqbrogxx6sp4jbgv5fmgf2ram5/lib/libgt
             est.so.1.15.2 ../../Filters/libPlatoFilters.a ../../data_layer/lib
             PlatoDataLayer.a ../../tools/libPlatoParser.a ../../tools/libPlato
             Exceptions.a ../../tools/libPlatoConsole.a /projects/NT_Morph/spac
             k/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/ipopt-3.14.5-
             n2elef7gvouebrulbo76xynizdxumof7/lib/libipopt.so ../../analyze/lib
             PlatoAnalyze.a /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.0
             4-cascadelake/gcc-11.4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbu
             bb64/lib/libboost_serialization.so.1.86.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.
             0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libmuelu-adapters.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libm
             uelu.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx
             3fiwy/lib/libintrepid2.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphr
             zsqgrybn6a7oyzzwcx3fiwy/lib/libifpack2.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libamesos2.so.15.0 /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-
             11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libml.
             so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-casca
             delake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy
             /lib/libgaleri-xpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrz
             sqgrybn6a7oyzzwcx3fiwy/lib/libgaleri-epetra.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libifpack.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/li
             bamesos.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.
             04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzz
             wcx3fiwy/lib/libtrilinosss.so.15.0 /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2at
             gphrzsqgrybn6a7oyzzwcx3fiwy/lib/libpercept.so.15.0 /projects/NT_Mo
             rph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/trili
             nos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libintrepid.so.15.
             0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake
             /gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/l
             ibstk_expreval.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ub
             untu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn
             6a7oyzzwcx3fiwy/lib/libstk_emend.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libstk_balance_lib.so.15.0 /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libs
             tk_tools_lib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a
             7oyzzwcx3fiwy/lib/libstk_transfer_utils_lib.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libstk_transfer.s
             o.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascad
             elake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/
             lib/libstk_io_util.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqg
             rybn6a7oyzzwcx3fiwy/lib/libstk_io.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.
             0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libstk_mesh_base.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libsh
             ards.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx
             3fiwy/lib/libstk_search.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgph
             rzsqgrybn6a7oyzzwcx3fiwy/lib/libstk_math.so.15.0 /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/trilino
             s-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libstk_topology.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib
             /libzoltan2.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7
             oyzzwcx3fiwy/lib/libstk_coupling.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libstk_util_command_line.so.
             15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadel
             ake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/li
             b/libstk_util_diag.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqg
             rybn6a7oyzzwcx3fiwy/lib/libstk_util_registry.so.15.0 /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/tri
             linos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libstk_util_env.
             so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-casca
             delake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy
             /lib/libstk_util_parallel.so.15.0 /projects/NT_Morph/spack/opt/spa
             ck/linux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atg
             phrzsqgrybn6a7oyzzwcx3fiwy/lib/libstk_util_util.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libanasazitpe
             tra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3
             fiwy/lib/libModeLaplace.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgph
             rzsqgrybn6a7oyzzwcx3fiwy/lib/libanasaziepetra.so.15.0 /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/tr
             ilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libanasazi.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib
             /libbelosxpetra.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgryb
             n6a7oyzzwcx3fiwy/lib/libbelostpetra.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libbelosepetra.so.15.0 /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc
             -11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libbe
             los.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3
             fiwy/lib/libaztecoo.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsq
             grybn6a7oyzzwcx3fiwy/lib/libxpetra-sup.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libxpetra.so.15.0 /pro
             jects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-1
             1.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libepet
             raext.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04
             -cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwc
             x3fiwy/lib/libtriutils.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphr
             zsqgrybn6a7oyzzwcx3fiwy/lib/libnemesis.so.15.0 /projects/NT_Morph/
             spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-
             15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libio_info_lib.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/li
             bIonit.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.0
             4-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzw
             cx3fiwy/lib/libIotr.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsq
             grybn6a7oyzzwcx3fiwy/lib/libIohb.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libIogs.so.15.0 /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/tr
             ilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libIotm.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/li
             bIogn.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04
             -cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwc
             x3fiwy/lib/libIovs.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqg
             rybn6a7oyzzwcx3fiwy/lib/libIonull.so.15.0 /projects/NT_Morph/spack
             /opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.
             0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libIocgns.so.15.0 /projects
             /NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0
             /trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libIopg.so.1
             5.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadela
             ke/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib
             /libIoexnl.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7o
             yzzwcx3fiwy/lib/libIoex.so.15.0 /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgph
             rzsqgrybn6a7oyzzwcx3fiwy/lib/libIoss.so.15.0 /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15
             .0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libpamgen_extras.so.15.0
              /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/
             gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/li
             bpamgen.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.
             04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzz
             wcx3fiwy/lib/libzoltan.so.15.0 -lm /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/zlib-1.3.1-7a4jd4kjfb
             4ibj2jxkif5q4bhu7unejy/lib/libz.so /projects/NT_Morph/spack/opt/sp
             ack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cgns-4.4.0-6r4qj5zny7
             bp3dxmzrzz336vecz5ojiv/lib/libcgns.so /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/parmetis-4.0.3-dl7
             qtixst4tzs6cuewiim7awc3lgamj5/lib/libparmetis.so /projects/NT_Morp
             h/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/metis-5
             .1.0-7i6j6aupbjpbichycprrgckxc22fzg33/lib/libmetis.so /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/tr
             ilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libaprepro_lib.
             so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-casca
             delake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy
             /lib/libmapvarlib.so.15.0 /projects/NT_Morph/spack/opt/spack/linux
             -ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgr
             ybn6a7oyzzwcx3fiwy/lib/libsuplib.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libsupes.so.15.0 /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/t
             rilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libexodus_for.
             so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-casca
             delake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy
             /lib/libsuplib_cpp.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqg
             rybn6a7oyzzwcx3fiwy/lib/libsuplib_c.so.15.0 /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.
             0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libchaco.so.15.0 /project
             s/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.
             0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libexoIIv2f
             or32.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-
             cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx
             3fiwy/lib/libexodus.so.15.0 /projects/NT_Morph/spack/opt/spack/lin
             ux-ubuntu24.04-cascadelake/gcc-11.4.0/parallel-netcdf-1.14.0-or677
             zq2zjpdgkfygc35rzakquqlnq56/lib/libpnetcdf.so /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/netcdf-c-4
             .9.2-e5fgq6b523qcnzx7yqouagpcxdjfmyt3/lib/libnetcdf.so /projects/N
             T_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/t
             rilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libtacho.so.15
             .0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelak
             e/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/
             libtpetraext.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubun
             tu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a
             7oyzzwcx3fiwy/lib/libtpetrainout.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libtpetra.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libtpetraclas
             sic.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3
             fiwy/lib/libkokkostsqr.so.15.0 /projects/NT_Morph/spack/opt/spack/
             linux-ubuntu24.04-cascadelake/gcc-11.4.0/cuda-11.6.2-uiawpskp4e2fo
             bfsb7nxwrf6hg62h6t4/lib64/libcusolver.so /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libepetra.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libminitensor
             .so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-casc
             adelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiw
             y/lib/libsacado.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-u
             buntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgryb
             n6a7oyzzwcx3fiwy/lib/libteuchoskokkoscomm.so.15.0 /projects/NT_Mor
             ph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/trilin
             os-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libteuchoskokkoscom
             pat.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3
             fiwy/lib/libteuchosnumerics.so.15.0 /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2a
             tgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libteuchoscomm.so.15.0 /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/
             trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libteuchospar
             ameterlist.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu
             24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7o
             yzzwcx3fiwy/lib/libteuchosparser.so.15.0 /projects/NT_Morph/spack/
             opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0
             -cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libkokkoskernels.so.15.0 /pr
             ojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-
             11.4.0/netlib-lapack-3.12.0-lcamqvzslbzgombid64fij2wsaus4263/lib/l
             iblapack.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/openblas-0.3.28-rzrngv3xo34q3bwyn574sunnrcdv
             smpa/lib/libopenblas.so /projects/NT_Morph/spack/opt/spack/linux-u
             buntu24.04-cascadelake/gcc-11.4.0/metis-5.1.0-7i6j6aupbjpbichycprr
             gckxc22fzg33/lib/libmetis.so /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzs
             qgrybn6a7oyzzwcx3fiwy/lib/libteuchosremainder.so.15.0 /projects/NT
             _Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/tr
             ilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libteuchoscore.
             so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-casca
             delake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy
             /lib/libkokkossimd.so.15.0 /projects/NT_Morph/spack/opt/spack/linu
             x-ubuntu24.04-cascadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqg
             rybn6a7oyzzwcx3fiwy/lib/libkokkosalgorithms.so.15.0 /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/tril
             inos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3fiwy/lib/libkokkoscontaine
             rs.so.15.0 /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-ca
             scadelake/gcc-11.4.0/trilinos-15.0.0-cn2atgphrzsqgrybn6a7oyzzwcx3f
             iwy/lib/libkokkoscore.so.15.0 /usr/lib/x86_64-linux-gnu/libdl.a /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc
             -11.4.0/hwloc-2.11.1-6p462t5royh767yylbsucsxjcixhdnho/lib/libhwloc
             .so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadela
             ke/gcc-11.4.0/cuda-11.6.2-uiawpskp4e2fobfsb7nxwrf6hg62h6t4/lib64/l
             ibcublas.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-c
             ascadelake/gcc-11.4.0/cuda-11.6.2-uiawpskp4e2fobfsb7nxwrf6hg62h6t4
             /lib64/libcublasLt.so /projects/NT_Morph/spack/opt/spack/linux-ubu
             ntu24.04-cascadelake/gcc-11.4.0/cuda-11.6.2-uiawpskp4e2fobfsb7nxwr
             f6hg62h6t4/lib64/libculibos.a /projects/NT_Morph/spack/opt/spack/l
             inux-ubuntu24.04-cascadelake/gcc-11.4.0/cuda-11.6.2-uiawpskp4e2fob
             fsb7nxwrf6hg62h6t4/lib64/libcufft.so /projects/NT_Morph/spack/opt/
             spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/cuda-11.6.2-uiawpsk
             p4e2fobfsb7nxwrf6hg62h6t4/lib64/libcudart.so /projects/NT_Morph/sp
             ack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.
             0-ydrgrzxij44ld6jc2uxtu3adthbubb64/lib/libboost_stacktrace_from_ex
             ception-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04
             -cascadelake/gcc-11.4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbub
             b64/lib/libboost_stacktrace_from_exception.so /projects/NT_Morph/s
             pack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86
             .0-ydrgrzxij44ld6jc2uxtu3adthbubb64/lib/libboost_filesystem-mt.so 
             /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/g
             cc-11.4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64/lib/libboo
             st_filesystem.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24
             .04-cascadelake/gcc-11.4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adth
             bubb64/lib/libboost_graph-mt.so /projects/NT_Morph/spack/opt/spack
             /linux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-ydrgrzxij44
             ld6jc2uxtu3adthbubb64/lib/libboost_graph.so /projects/NT_Morph/spa
             ck/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0
             -ydrgrzxij44ld6jc2uxtu3adthbubb64/lib/libboost_program_options-mt.
             so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelak
             e/gcc-11.4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64/lib/lib
             boost_program_options.so /projects/NT_Morph/spack/opt/spack/linux-
             ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-ydrgrzxij44ld6jc2u
             xtu3adthbubb64/lib/libboost_regex-mt.so /projects/NT_Morph/spack/o
             pt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-ydr
             grzxij44ld6jc2uxtu3adthbubb64/lib/libboost_regex.so /projects/NT_M
             orph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boos
             t-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64/lib/libboost_serializati
             on-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-casc
             adelake/gcc-11.4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64/l
             ib/libboost_serialization.so /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-ydrgrzxij44ld6
             jc2uxtu3adthbubb64/lib/libboost_wserialization-mt.so /projects/NT_
             Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boo
             st-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64/lib/libboost_wserializa
             tion.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-casca
             delake/gcc-11.4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64/li
             b/libboost_stacktrace_addr2line-mt.so /projects/NT_Morph/spack/opt
             /spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-ydrgr
             zxij44ld6jc2uxtu3adthbubb64/lib/libboost_stacktrace_addr2line.so /
             projects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gc
             c-11.4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64/lib/libboos
             t_stacktrace_backtrace-mt.so /projects/NT_Morph/spack/opt/spack/li
             nux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-ydrgrzxij44ld6
             jc2uxtu3adthbubb64/lib/libboost_stacktrace_backtrace.so /projects/
             NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/
             boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64/lib/libboost_stacktr
             ace_basic-mt.so /projects/NT_Morph/spack/opt/spack/linux-ubuntu24.
             04-cascadelake/gcc-11.4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthb
             ubb64/lib/libboost_stacktrace_basic.so /projects/NT_Morph/spack/op
             t/spack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-ydrg
             rzxij44ld6jc2uxtu3adthbubb64/lib/libboost_stacktrace_noop-mt.so /p
             rojects/NT_Morph/spack/opt/spack/linux-ubuntu24.04-cascadelake/gcc
             -11.4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3adthbubb64/lib/libboost
             _stacktrace_noop.so /projects/NT_Morph/spack/opt/spack/linux-ubunt
             u24.04-cascadelake/gcc-11.4.0/boost-1.86.0-ydrgrzxij44ld6jc2uxtu3a
             dthbubb64/lib/libboost_system-mt.so /projects/NT_Morph/spack/opt/s
             pack/linux-ubuntu24.04-cascadelake/gcc-11.4.0/boost-1.86.0-ydrgrzx
             ij44ld6jc2uxtu3adthbubb64/lib/libboost_system.so
     2098    make[2]: Leaving directory '/projects/NT_Morph/engine/build'
     2099    [ 92%] Built target PlatoXMLGenerator_UnitTester
     2100    make[1]: Leaving directory '/projects/NT_Morph/engine/build'
  >> 2101    make: *** [Makefile:149: all] Error 2

See build log for details:
  /tmp/hansen/spack-stage/spack-stage-platoengine-develop-nuszvidlcq45p7edel25j3e557wth73v/spack-build-out.txt

==> Warning: Skipping build of platoanalyze-develop-td7mtynafmif5bntawvibi5pra2vsytd since platoengine-develop-nuszvidlcq45p7edel25j3e557wth73v failed
==> Warning: Skipping build of morphormtests-main-owiffgvbxpr37jnp75nemgue2owoblyp since platoanalyze-develop-td7mtynafmif5bntawvibi5pra2vsytd failed
==> Error: morphormtests-main-owiffgvbxpr37jnp75nemgue2owoblyp: Package was not installed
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
Test project /projects/NT_Morph/engine/build
    Start 1: PlatoTools_UnitTester
1/5 Test #1: PlatoTools_UnitTester ............   Passed    0.32 sec
    Start 2: PlatoXMLGenerator_UnitTester
2/5 Test #2: PlatoXMLGenerator_UnitTester .....   Passed    0.65 sec
    Start 3: Plato_Operations_UnitTester
3/5 Test #3: Plato_Operations_UnitTester ......   Passed    0.28 sec
    Start 4: PlatoSu2ToExodus_UnitTester
4/5 Test #4: PlatoSu2ToExodus_UnitTester ......   Passed    0.01 sec
    Start 5: PlatoMainUnitTester
Could not find executable /projects/NT_Morph/engine/build/apps/services/unittest/PlatoMainUnitTester
Looked in the following places:
/projects/NT_Morph/engine/build/apps/services/unittest/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/Release/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/Release/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/Debug/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/Debug/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/MinSizeRel/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/MinSizeRel/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/RelWithDebInfo/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/RelWithDebInfo/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/Deployment/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/Deployment/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/Development/PlatoMainUnitTester
/projects/NT_Morph/engine/build/apps/services/unittest/Development/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/Release/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/Release/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/Debug/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/Debug/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/MinSizeRel/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/MinSizeRel/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/RelWithDebInfo/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/RelWithDebInfo/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/Deployment/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/Deployment/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/Development/PlatoMainUnitTester
projects/NT_Morph/engine/build/apps/services/unittest/Development/PlatoMainUnitTester
Unable to find executable: /projects/NT_Morph/engine/build/apps/services/unittest/PlatoMainUnitTester
5/5 Test #5: PlatoMainUnitTester ..............***Not Run   0.00 sec

80% tests passed, 1 tests failed out of 5

Label Time Summary:
large    =   0.00 sec*proc (1 test)
small    =   1.26 sec*proc (4 tests)

Total Test time (real) =   1.26 sec

The following tests FAILED:
	  5 - PlatoMainUnitTester (Not Run)
Errors while running CTest
Output from these tests are in: /projects/NT_Morph/engine/build/Testing/Temporary/LastTest.log
Use "--rerun-failed --output-on-failure" to re-run the failed cases verbosely.
+ '[' 8 -ne 0 ']'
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
+ cp /projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log /projects/NT_Morph/nightly/engine.wiki/Details/CUDAMorphorm_tests.md
cp: cannot stat '/projects/NT_Morph/morphormtests/build/Testing/Temporary/LastTest.log': No such file or directory
+ cp /projects/NT_Morph/nightly_test.log /projects/NT_Morph/nightly/engine.wiki/Details/nightly_test.md
