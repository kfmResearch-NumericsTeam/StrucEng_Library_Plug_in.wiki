## Build
The build system is captured in a vagrant image. Please consider the notes in [/tools/vagrant](https://github.com/kfmResearch-NumericsTeam/StrucEng_Library_Plug_in/tree/master/tools/vagrant) in the source distribution for the setup of the vagrant container. There is a [Github Action](https://github.com/kfmResearch-NumericsTeam/StrucEng_Library_Plug_in/actions) which reuses the same vagrant setup scripts to build and test StrucEng Lib on each commit.

## Release
StrucEng Lib Release management is captured in [/tools/distrib/](https://github.com/kfmResearch-NumericsTeam/StrucEng_Library_Plug_in/tree/master/tools/distrib). Rhino uses a proprietary package manager, [yak.exe](https://developer.rhino3d.com/guides/yak/what-is-yak/#:~:text=Note,manage%20plug%2Dins%20and%20more), to create a packaged artifact and publish to Rhino store.


## Github Workflows
#### [distrib.sh build](https://github.com/kfmResearch-NumericsTeam/StrucEng_Library_Plug_in/actions/workflows/distrib_sh_build.yml)
Main Build workflow, uses vagrant build script to build the project in an ubuntu-box. This ensures continuous integration and checks that the build is reproducible.

#### [dotnet build](https://github.com/kfmResearch-NumericsTeam/StrucEng_Library_Plug_in/actions/workflows/dotnet_build.yml)
Builds the solution with dotnet on a windows host. This is for testing to ensure a build outside of vagrant box.
#### [Deploy](https://github.com/kfmResearch-NumericsTeam/StrucEng_Library_Plug_in/actions/workflows/deploy.yml)

## Design Notes
StrucEng Lib implements a MVVM pattern to separate UI boiler plate code from presentation and business logic. Since UI code is described in C#, it is a key goal to keep UI code as simple and straight forward as possible.

To unify code, we align with the following key decisions:

- Eto components are described in C#. A view containing constructions of Eto component is suffixed with _View_.
- Eto components in _View_ classes use bindings to sync their state with a _ViewModel_.
- If an action is not complicated, a _ViewModel_ may implement it directly with a _RelayCommand_. Otherwise the action is implemented in a class prefixed with _Exec_. Action classes inherit from _CommandBase_.
- Every ViewModel inherits from _StrucEngLib#ViewModelBase_ and is suffixed with _ViewModel_.
- Where possible, every _View_ contains a corresponding _ViewModel_ class.
- A _ViewModel_ is instantiated first and typically stored for later access in a shared context class. A _ViewModel_ is then passed via constructor when instantiating a _View_ class.
- There are two ways to sync model state with view model state: Legacy classes (for instance those for LinFE) sync view model state on every change to their corresponding model class. This is a decision up to each class. To unify sync, a _ViewModel_ may chose to implement _ViewModelBase#UpdateModel_ and _ViewModelBase#UpdateViewModel_ to sync state. These methods are called after init and before code emit.