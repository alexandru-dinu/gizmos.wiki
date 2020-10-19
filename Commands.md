# Git

**remove files**
```
git ls-files --deleted -z | xargs -0 git rm
```

**add origin**
```
git remote set-url origin git@github.com:USERNAME/REPOSITORY.git
```

**list tracked files**
```
git ls-tree -r master --name-only
```

**untrack directory**
```
git rm --cached -r <dir>
```

**show local branch history**
```
git log --graph --all --oneline
```

**list files in commit**
```
git diff-tree --no-commit-id --name-only -r <commit>
```

**revert to commit**
```
git reset --soft|--hard <ID>
```

**update from master and put <branch> changes on top**
```
git fetch --all
git rebase origin/master
```
  
**overwrite local changes with remote**
```
git fetch --all
git reset --hard origin/<branch>
```

**delete a commit from local and remote, and push**
```
git reset --hard HEAD~
git push origin +master
```

# Linux

**gdb**
```
r < <(python -c "print '\x41'*36" | binary)
r <<< $(python -c "print '\x41'*36")
```

**build cscope**
```
find <dir_path> -path ".*" -prune -o -regex ".*\.[ch]\(pp\)?$" -print > cscope.files.aux
xargs -I{lin} echo \"{lin}\" < cscope.files.aux > cscope.files
cscope -b -q
```

**ssh**
```
sudo /etc/init.d/ssh start/stop

PC1> ssh -l <user> <host> -R <port>:localhost:22 [-o ServerAliveInterval=<x>]
PC2> ssh -l <user> <host> ; ssh -l root localhost -p <port>

ssh-keygen -t rsa -b 4096 -C "<comment>"
ssh-copy-id -i <key> <user>@<host>

eval $(ssh-agent -s) && ssh-add ~/.ssh/<private_key>
```

**kill process using its window**
```
xprop _NET_WM_PID | cut -d' ' -f3
{click on window}
```

**GCC flags**
```
-Wall -Wextra -Wshadow -Wnon-virtual-dtor -Wold-style-cast 
-Wcast-align -Wunused -Woverloaded-virtual -Wconversion -Wsign-conversion
```

**qpaeq**
```
$ pactl load-module module-equalizer-sink
$ pactl load-module module-dbus-protocol
```

**pkgs**
```
autopep8 - python indentation
ansiweather, repren, mtr, progress
```

**boot from usb from grub-menu**
```
ls (hd<x>,gpt<y>) # find uuid
insmod part_gpt
insmod fat
insmod search_fs_uuid
insmod chain
search --fs-uuid --set=root <uuid>
chainloader /efi/boot/bootx64.efi
boot
```

**mingw-w64**
```
32-bit Windows executable with:
i686-w64-mingw32-gcc -o main32.exe main.c
64-bit Windows executable with:
x86_64-w64-mingw32-gcc -o main64.exe main.c
```

**libs**
```
.so = shared object (shared library)
    gcc -fPIC -c <src>.c
    gcc -shared <src>.o -o lib<name>.so
    gcc main.c -l<name> -L<lib_location>
    LD_LIBRARY_PATH=<lib_location> ./main


.a = static library
    gcc -c <src>.c
    ar rc lib<name>.a <src>.o
    gcc main.c -l<name> -L<lib_location>
```

**fep.grid.pub.ro**
```
qsub -q ibm-nehalem.q -cwd script.sh
qsub -q campus-haswell.q -cwd script.sh
qstat [-g c]
```

**OpenMPI**
```
mpirun -np <nProcessors> a.out
qsub -cwd -pe openmpi*1 <nMachines> script.sh
```

# Windows

**libs**
```
.lib = static library
    cl /c <src>.c
    lib /out:<name>.lib <src>.obj
    cl /out:main.exe main.obj <name>.lib

.dll = dynamic link library
* explicit exporting of symbols: __declspec(dll<import/export>)

cl /c <src>.c
link /dll /out:<name>.dll /implib:<name>.dll <src>.obj
link /out:main.exe main.obj <name>.lib
```

```
cl /EHsc /GR /nologo /Zi /Debug <src>

findstr /spin /c:<what> <where>

dir -Path <path> -Filter <filter> -Recurse | % { $_.FullName }
dir -Path <path> -Filter <filter> -Recurse -ErrorAction SilentlyContinue -Force # more detailed

format <drive_letter>: /fs:<filesystem> /v:<volume_name> [/q]

dism /Capture-Image /ImageFile:<path> /CaptureDir:<drive> /Name:<name>
dism /Apply-Image /ImageFile:<path> /Index:1 /ApplyDir:<drive>

handle.exe | findstr /i <path>

C:\Windows\System32\config\systemprofile\AppData\Local\CrashDumps
C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\Common7\IDE\devenv.exe
```