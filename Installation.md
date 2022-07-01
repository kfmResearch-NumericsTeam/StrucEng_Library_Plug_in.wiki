## Prerequisites
### Rhino
StrucEng Lib is a Plugin for Rhino. Download Rhino from https://www.rhino3d.com/7/new/.  
ETH Zurich members can use a [a floating license with Rhino Cloud Zoo](https://web.archive.org/web/20220701094920/https://gramaziokohler.arch.ethz.ch/teaching-materials/00_installation/1_rhino/) when connected with VPN.

### COMPAS-FEA
StrucEng Lib depends on Python packages installed on your machine. In order to use StrucEng Lib, [install compas-fea as described here](https://github.com/kfmResearch-NumericsTeam/StrucEng_Library/wiki/Installation-of-COMPAS-FEA-1).


## Install
### Via Rhino Package Manager
The easiest way to install StrucEngLibrary Plugin is with Rhino 7's Package Manager. Type `PackageManager` in Rhino Command line and search for `StrucEngLibPlugin` in the search bar.

Select the latest version, then Install, and restart Rhino.

[[https://user-images.githubusercontent.com/2311941/172725314-50b9c44b-6e56-4fe9-98b7-8c7836ac4053.png|width=800px]]

- If you are interested in developer builds, enable `Include pre-releases` (Recommended).
- Ensure you have a recent Rhino Version installed as older versions cause issues with Rhino Panels.

## Menubar Integration
Upon restart, StrucEngLib integrates into Rhino menubar and is accessible under Tools - StrucEngLib Plugin:

[[https://user-images.githubusercontent.com/2311941/172724767-9abfdd50-2c0e-4add-b97e-b559779f3c70.png|width=500px]]

