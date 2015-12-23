# Build

## Environment Configuration
* OS: Windows7<br>
Note: This wiki is build on windows7 32-bit system, for 64-bit system, please download corresponding software.
* Install [CMake](https://cmake.org/files/v3.4/cmake-3.4.1-win32-x86.exe)<br>
Note: If ask you about adding to the Path environment variable. Press `Yes`, or set Path environment variable manually.
* Install [Python](https://www.python.org/ftp/python/2.7.7/python-2.7.7.msi)
* Install [Visual Studio 2008](https://www.microsoft.com/en-us/download/details.aspx?id=7873)
* Install WinCE 6.0 emulator.<br>
This should be offered by head unit OEM.

## Build
* Clone SmartDeviceLink reporsitory(git clone https://github.com/APCVSRepo/sdl_core_v3.6_wince.git) or directly download zip archive file.
* Open windows command prompt(cmd.exe) or run other Unix style bash on windows such as git Bash 
* Go to directory of cloned repository
* Make a new build directory and go to build directory
Suggest make build directory with same level of source code directory in order to keep source code clean
* Run CMake command:
`CMake -G "Visual Studio 9 2008" -DCMake_BUILD_TYPE="Release" -DCMAKE_WINCE_SDK="xxx" -DPORT=WinCE -DPROJECT_SDK_NAME="xxx" /Path/to/source/code`<br>
Note: Default CMake_BUILD_TYPE value is "debug" type, should be specified if need "Release" type, CMAKE_WINCE_SDK value is WinCE 6.0 emulator name, should be offered by OEM for their WinCE. PROJECT_SDK_NAME here specify the USB library will be used in sdl core, mostly, this variable is not needed, it will use libusb to realize USB function, if this variable is used, should modify the codes in sdl core about USB function according to customized USB connection(such as iAP). For generating a dynamic library, should add open variable BUILD_TARGET_LIBRARY=ON.
* After CMake configuration and generation both done, there will have a smartDeviceLinkCore.sln file, open it with Visual Studio 2008
* Set smartDeviceLink project as startup, choose right value in configuration manager corresponding with CMake variables CMake_BUILD_TYPE value and CMAKE_WINCE_SDK value.
* Find the project ApplicationManager in Solution Explorer window, right click then select "Project Depencies..." in menu list. Checked "HMI_API", "MOBILE_API" and "v4_protocol_v1_2_no_extra" under "Depends on" window. Click OK button.
* Find the ALL_BUILD project, right click and then choose "Build" to build, waiting build is finished. Find the INSTALL project, right click and then choose "Build" to build, waiting build is finished.
* After building done the executable file will be located in %BUILD_DIR%\bin

# Run
* Clone [Web HMI] (https://github.com/LuxoftSDL/sdl_hmi.git)
* Open `index.html` from Web HMI repository using Google Chrome browser
* Copy all files in %BUILD_DIR%\bin directory that generated in Build steps
* Run smartDeviceLink.exe file