## Different kinds of PDB files

Let's take a simple project hierarchy.

```
 src/
   a.cpp
   b.cpp
 obj/
   a.obj
   b.obj
   project.pdb   <--- made by cl.exe /Zi
 output/
   project.exe
   project.pdb   <--- made by link.exe /debug
```

We can see there are 2 `project.pdb` files. The one in the `obj` folder is made by `cl.exe`, the other one by `link.exe`.

To build `output/project.pdb`, the linker can collect debug information from `obj/project.pdb` or from the object files themselves.

## Caching support

When building 


