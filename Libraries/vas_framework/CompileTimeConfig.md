# VAS Framework Compile Time Configuration
Configurations is very improtant to almost all application.  
It change the behaviour of the application and even remember what the application done recently.

Virtual Assistant Framework provide a series of "compile-time" configurations in the form of C++ Macro.

|Header|
|:---:|
|VASConfig.hpp|

---

## Description
The header file `VASConfig.hpp` contain all of the configurations that library will use.  
This include the options to turning off some of the module of the library.

The configurations are written as C++ Macro and wrapped under `#ifdef VAS_GLOB_CONFIG` macro, therefore just comment or uncomment the "#define" syntax that representing the setting.

## Avaliable Settings
|Settings|Description|Default|
|:---:|---|:---:|
|VAS_WINDOWS_MODE|Using Windows specific code for some functions to optimize the experience. It will make the code platfrom specific for Windows only.|ON|
|VAS_GEN_DLL|Generate DLL friendly library. This change the value of the macro `VAS_DECLSPEC` from empty to Microsoft specific dll export syntax (`__declspec(__dllexport)`).|OFF|
|VAS_USE_MIXER|Use SDL_mixer audio library. Comment out this macro will disable the audio functionality of the library (VAS Framework use SDL_mixer as its main audio library for audio play back). But the SDL's audio feature is still valid.<br><br>Note: Disable Audio Module will disable AudioManager too.|ON|
|VAS_USE_TTF|Use SDL_ttf font rendering engine. Disable this will turn off the functionality off text rendering feature such as sdl::TTF.|ON|

Tips:  
If you don't whant to use sdl_ttf or sdl_mixer for some reason. Turning them off will keep your dependency lower (you don't neet to include and link sdl_mixer or sdl_ttf into your project).

## Unuse Settings
There are also some settings are unuse currently. They might have any function in the future. 

|Settings|Description|
|:---:|---|
|VAS_USE_UTF16|Using utf-16 encoded string insteade of utf-8 or ANSI encoded string internally.|