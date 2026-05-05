Test repo to reproduce a zig cimport bug:

`zig build -Doptimize=ReleaseSafe` on Windows, or
`zig build -Dtarget=x86_64-windows -Doptimize=ReleaseSafe` on Linux/Mac

Gives:
```
$ zig build -Doptimize=ReleaseSafe
install
└─ install cimport_test
   └─ compile exe cimport_test ReleaseSafe native 2 errors
.zig-cache\o\2840401e43a0721270012f5acca6b2a3\c.zig:171:15: error: unused local constant
        const extern_local_wcscat_s = struct {
              ^~~~~~~~~~~~~~~~~~~~~
.zig-cache\o\2840401e43a0721270012f5acca6b2a3\c.zig:195:15: error: unused local constant
        const extern_local_wcscpy_s = struct {
              ^~~~~~~~~~~~~~~~~~~~~
error: 2 compilation errors
failed command: "C:\\code\\zig-x86_64-windows-0.16.0\\zig.exe" build-exe -OReleaseSafe --dep c "-Mroot=C:\\code\\cimport_test\\main.zig" -OReleaseSafe "-Mc=.zig-cache\\o\\2840401e43a0721270012f5acca6b2a3\\c.zig" -lc --cache-dir .zig-cache --global-cache-dir "C:\\Users\\david\\AppData\\Local\\zig" --name cimport_test --zig-lib-dir "C:\\code\\zig-x86_64-windows-0.16.0\\lib\\" --listen=-

```
