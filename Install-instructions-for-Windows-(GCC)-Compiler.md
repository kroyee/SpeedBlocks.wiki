# Downloads
| Files | Description |
| -- | -- |
| [Code::Blocks](http://www.codeblocks.org) | codeblocks-16.01mingw-setup.exe |
| [SFML 2.4.2](http://www.sfml-dev.org) | GCC 4.9.2 TDM(SJLJ) -> SFML-2.4.2-windows-gcc-4.9.2-tdm-32-bit |
| [TGUI 0.7.3](https://tgui.eu) | MinGW 4.9.2 TDM (SJLJ) ->   TGUI-0.7.3-mingw-4.9.2-tdm-32bit-for-SFML-2.4.2.zip |
| [Boost C++](http://www.boost.org) | boost_1_63_0.7z |

# Get source
```sh
git clone https://github.com/kroyee/SpeedBlocks C:/dev/SpeedBlocks
```
# Extract libraries
Extract SFML, TGUI, Boost C++ libraries to some location like ``C:\dev\SFML-2.4.2``, ``C:\dev\TGUI-0.7``, ``C:\dev\boost_1_63_0``.

# Code::Blocks
1. Install Code::Blocks. MinGW should be included if installed with the mingw-setup.exe file.
2. Create a new __empty project__.
3. Add files to the project.
4. Set project build options.

## Project build options
Apply following options for both Debug and Release configurations. (Click SpeedBlocks in the tree to apply to Debug and Release.)

### Search directories / Compiler
- ``C:\dev\SFML-2.4.2\include``
- ``C:\dev\TGUI-0.7\include``
- ``C:\dev\boost_1_63_0``

### Compiler settings / Compiler flags
- ``-std=c++11``

### Linker settings / Link libraries
Linker settings should be set separately for Debug and Release configurations. (Click Debug or Release in the tree.)
Don't add any files with ``-s`` (static libraries?) in the filename.
Add link libraries from SFML (``C:\dev\SFML-2.4.2\lib``) and TGUI (``C:\dev\TGUI-0.7\lib``).
For the debug configuration, add files with ``-d`` in the filename. For the release configuration, add files without ``-d`` in the filename.

# Running SpeedBlocks
1. Copy SFML DLLs (``C:\dev\SFML-2.4.2\bin``) and TGUI DLLs (``C:\dev\TGUI-0.7\lib``) into the output directory (depending on configuration, either ``C:\dev\SpeedBlocks\bin\Debug`` or ``C:\dev\SpeedBlocks\bin\Release``).
2. Copy ``libgcc_s_sjlj-1.dll`` and ``libstdc++-6.dll`` from ``C:\Program Files (x86)\CodeBlocks\MinGW\bin`` into the output directory.
3. Run from IDE or .exe file.