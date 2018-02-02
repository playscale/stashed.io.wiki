## One combination that will bypass the cache and fall back to CL.EXE
Stashed strives to be a zero-configuration tool that should not require massive changes to a build system to work. Due to internal workings of Microsoft's compiler tools, it is not possible to combine precompiled headers with PDB generation for each compilation unit (source file/object file). 

_**This does not mean the project cannot generate and use a PDB for debugging and other tools.**_

### Recommended Settings
It is recommended that projects use C7 (COFF format) debug information using the /Z7 switch. This prevents a conflict when also using precompiled headers (/Yc).

### What about PDBs?
Using /Z7 for source files will still generate the debug information needed by link.exe. When link.exe /debug is invoked, the PDB files are still generated for the project. This combination simply does not use the pdbserver internal service but instead stores the debug symbols with each object file.

For more details, see [[PDB]] on the wiki.

#### Microsoft's Documentation
More information can be found in Microsoft's [[linker documentation]](https://docs.microsoft.com/en-us/cpp/build/reference/debug-generate-debug-info)
