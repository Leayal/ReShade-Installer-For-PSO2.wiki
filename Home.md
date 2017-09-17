# Welcome to the ReShade-Installer-For-PSO2 wiki!

## Uninstallation
It's fairly simple: You just need to delete ReShade's files.
* Delete the folder `reshade-shaders` within `pso2_bin` folder (This folder contains SweetFX's profile, so beware if you want to keep your shader profile). You don't need to delete this folder if you want to disable the ReShade while keeping the profile and effects for later use.
* For those who installing with `Wrapper Installation`:
   * Delete the file `d3d9.dll` within `pso2_bin` folder.
   * Delete the file `d3d9.ini` within `pso2_bin` folder.
   * Delete the file `d3d9.log` within `pso2_bin` folder.
* For those who installing with `Safe Installation - With PSO2Plugin`:
   * Delete the file `ReShade3.dll` within `pso2_bin\Plugins` folder.
   * Delete the file `ReShade3.ini` within `pso2_bin\Plugins` folder.
   * Delete the file `ReShade3.log` within `pso2_bin\Plugins` folder.
* For those who installing with `Safe Installation - Without PSO2Plugin`:
   * Delete the file `ddraw.dll` within `pso2_bin` folder.
   * Delete the file `ddraw.ini` within `pso2_bin` folder.
   * Delete the file `ddraw.log` within `pso2_bin` folder.

# Questions???

## Why does ReShade hook WinSock module?
 Refer to [this issue on ReShade's github repo](https://github.com/crosire/reshade/issues/24#issuecomment-325354237)

## Why ReShade doesn't listen my keyboard??? (Can't open ReShade Menu or take screenshot with ReShade or toggle on/off an effect)
 It may be because the hook file is not `d3d9.dll` (I don't know about `dxdi.dll`, but I don't think it will work well either, atleast it won't without a decent injector). If you have configured the shader profile and use want to apply ReShade only, `Wrapper Installation` or `Safe Installation` doesn't matter. Otherwise you **should** pick `wrapper installation` so that you can use ReShade's in-game menu to configure the profile. Take a look at [**the Side notes**](https://github.com/Leayal/ReShade-Installer-For-PSO2#side-notes).

## Why ReShade3 can be used as if it's a pso2 plugins???
 I don't really know about this. But this is the guess back then when I mess up with my game:
 - pso2h.dll use `LoadLibrary` API to load the .dll files in `Plugins` folder.
 - ReShade3 has dll entry point (this is the reason why `LoadLibrary` worked) while also having all the proxy DirectX and OpenGL api (This is the reason why the gameguard doesn't crash anymore if you put the .dll as `d3d9.dll`)
 
 This is just my vague guess. I don't confirm anything.

## Any differences between `Installer` and `WebInstaller`???
 Yes, it does.
 * Installer:
   * Advantages:
     * It does not require internet access.
   * Disadvantages:
     * It contains the shader effect packages within itself, which mean the shader effect files may be out-dated in the future.
     * It contains reshade's library too, which mean the hook file may be out-dated in the future.
     * (I'll repack once in awhile if possible)
 * WebInstaller:
   * Advantages:
     * It downloads the [reshade's shader effect files](https://github.com/crosire/reshade-shaders) and [the other files](https://github.com/Leayal/ReShade-Installer-For-PSO2/tree/master/Web-Installer-Files) from the internet. Which means the shader effect files should be latest **at the time you use the WebInstaller**.
   * Disadvantages:
     * It requires internet access (and it should be a stable one).