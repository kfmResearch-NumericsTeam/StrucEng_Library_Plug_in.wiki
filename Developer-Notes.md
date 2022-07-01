## Build Code
The build system is captured in a vagrant image. Please consider the notes in [/tools/vagrant](https://github.com/kfmResearch-NumericsTeam/StrucEng_Library_Plug_in/tree/master/tools/vagrant) in the source distribution for the setup of the vagrant container. There is a [Github Action](https://github.com/kfmResearch-NumericsTeam/StrucEng_Library_Plug_in/actions) which reuses the same vagrant setup scripts to build and test StrucEng Lib on each commit.

## Release a new Version
StrucEng Lib Release management is captured in [/tools/distrib/](https://github.com/kfmResearch-NumericsTeam/StrucEng_Library_Plug_in/tree/master/tools/distrib). Rhino uses a proprietary package manager, [yak.exe](https://developer.rhino3d.com/guides/yak/what-is-yak/#:~:text=Note,manage%20plug%2Dins%20and%20more), to create a packaged artifact and publish to Rhino store.


## Github Workflows
#### [distrib.sh build](https://github.com/kfmResearch-NumericsTeam/StrucEng_Library_Plug_in/actions/workflows/distrib_sh_build.yml)
Main Build workflow, uses vagrant build script to build the project in an ubuntu-box. This ensures continuous integration and checks that the build is reproducible.

#### [dotnet build](https://github.com/kfmResearch-NumericsTeam/StrucEng_Library_Plug_in/actions/workflows/dotnet_build.yml)
Builds the solution with dotnet on a windows host. This is for testing to ensure a build outside of vagrant box.
#### Deploy

## Design Notes
