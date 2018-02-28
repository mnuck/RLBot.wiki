nim c -d:release --header --noMain --app:lib core.nim

You now have core.[dll|lib] in RLBot/borg and core.[c|h] in RLBot/borg/nimcache

open Borg.sln in VS2017, select Release, mash F7

You now have Borg.exe in RLBot/borg/Borg/x64/Release. copy that to RLBot/borg so it's alongside the dll

start Borg.exe from the command line

start python