## Get a local copy of matRad

To get a local copy of [matRad](https://github.com/e0404/matRad) you have two options:

1. [Download the .zip folder](#getCopy1)
2. [Clone the Repository](#getCopy2)

<a name="getCopy1" />

## Downloading the matRad.zip folder

To get a copy of matRad you can either download the *.zip folder from the [matRad repository on Github](https://github.com/e0404/matRad) or use [this link](https://github.com/e0404/matRad/archive/master.zip).

Once you downloaded the _matRad.zip_ folder you can unzip the files to your desired location and [execute matRad](https://github.com/e0404/matRad/wiki/How-to-execute-matRad).

<a name="getCopy2" />

## Cloning the matRad Repository

For more sophisticated code development and collaboration with the matRad development team, we recommend using the git workflow. If you have never worked with a git repository, you might want to have a look at the [github guides](https://guides.github.com/) first.

If you want to use the git workflow, the first step is to [fork](https://help.github.com/articles/fork-a-repo/) the matRad repository. Afterwards you can [clone](https://help.github.com/articles/cloning-a-repository/) your fork of matRad and locally [execute](https://github.com/e0404/matRad/wiki/How-to-execute-matRad) the code and work on code developments. If the included MCsquare or ompMC binaries are not working on your system (or you want to change their source code), you can  also clone the [submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules) with
`git clone --recurse-submodules` which are then used by matRad to compile the binaries from source.

Having your personal fork on github has the advantage that you can keep track of your own developments, constantly receive updates from the master git repository, and eventually send pull requests for your changes to be incorporated in the master git repository. We are excited about any potential contribution. What are you waiting for?