# Local build with MSVC (Microsoft Visual Studio C++)
This is done with Microfost Visual Studio Community 2022.
## Prerequisite
* vcpkg to setup C/C++ libraries dependencies : Checkout https://github.com/microsoft/vcpkg
* coturn sources : Checkout this (or official : https://github.com/coturn/coturn) !

## Build
### vcpkg
1. **On your local vcpkg checkout directory :** Launch _bootstrap-vcpkg.bat_
2. **Set environments variables :**
```
set RUNVCPKG_VCPKG_ROOT=[Your_vcpkg_chekout_dir]
set VCPKG_ROOT=[Your_vcpkg_chekout_dir]
set RUNVCPKG_VCPKG_ROOT_OUT=[Your_vcpkg_chekout_dir]
```

Possible issue : "The argument '& {& 'D:\Projets\vcpkg\scripts\bootstrap.ps1' }' is not recognized as the name of a script file. Check the spelling of the name, or if a path was included, verify that the path is correct and try again."
Change this line on bootstrap-vcpkg.bat
```
powershell.exe -NoProfile -ExecutionPolicy Bypass "& {& '%~dp0scripts\bootstrap.ps1' %*}"
```
To
```
powershell.exe -NoProfile -ExecutionPolicy Bypass "%~dp0scripts\bootstrap.ps1"
```

### coturn
1. **On your coturn checkout dir, make a build dir :**
```
cd [You_coturn_checkout_dir]
cmake -E make_directory build
```
2. **Setup dependencies :**

***
On a 64 bits system :
```
cd [You_coturn_checkout_dir]\build
[Your_vcpkg_chekout_dir]\vcpkg.exe install --triplet x64-windows
```
***
On a 32 bits system :
```
cd [You_coturn_checkout_dir]\build
[Your_vcpkg_chekout_dir]\vcpkg.exe install --triplet x86-windows
```
***
3. **Build coturn** : (VS tools v143)
***
On a 64 bits system :
```
cd [You_coturn_checkout_dir]\build
cmake ../ -A x64 -T v143 -DWITH_MYSQL=OFF -DBUILD_SHARED_LIBS=OFF -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=build/install -DCMAKE_TOOLCHAIN_FILE=[Your_vcpkg_chekout_dir]/scripts/buildsystems/vcpkg.cmake
```
***
On a 32 bits system :
```
cd [You_coturn_checkout_dir]\build
cmake ../ -A x86-T v143 -DWITH_MYSQL=OFF -DBUILD_SHARED_LIBS=OFF -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=build/install -DCMAKE_TOOLCHAIN_FILE=[Your_vcpkg_chekout_dir]/scripts/buildsystems/vcpkg.cmake
```
***

After that, you can open "**[You_coturn_checkout_dir]\build\coturn.sln**" with MSVC to modify, build and debug your solution.