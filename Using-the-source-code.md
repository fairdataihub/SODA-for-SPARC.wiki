The front-end (Graphical User Interface or GUI) of SODA is built with [Electron](https://www.electronjs.org/), an open-source framework developed and maintained by GitHub that conveniently combines Node.js, HTML, CSS, and Javascript, while the back-end is developed in Python (v3.6). The application is inspired by a [GitHub repository](https://github.com/fyears/electron-python-example) and a [Medium blog](https://medium.com/@abulka/electron-python-4e8c807bfa5e). All source codes and files are shared with an open-source license ([MIT](https://github.com/fairdataihub/SODA-for-SPARC/blob/main/LICENSE)) to permit user modification without restrictions. The folder structure for the source code is based on the Electron standards and similar to the [Electron Demo Application](https://github.com/electron/electron-api-demos).

_**Pre-requisites:**_ _[Anaconda (Python 3 version)](https://www.anaconda.com/products/individual), [Python 2](https://www.python.org/downloads/)_

### Download source code from the GitHub repository
Either download the zip folder from the GitHub repository or run the following command from your bash shell

```
git clone https://github.com/fairdataihub/SODA-for-SPARC.git
```

### Installing [C++ development libraries](https://www.npmjs.com/package/node-gyp) 
<!--- uncomment when adding the validator 
and [Emacs](https://www.gnu.org/software/emacs/)
--->

_**Windows**_
* Download [Visual Studio 2017](https://download.visualstudio.microsoft.com/download/pr/dfb60031-5f2b-4236-a36b-25a0197459bc/789aa74d8838804c37e2d0ea484e5d9a4958bc5cc5d2f6132542f2b637b9c17d/vs_Community.exe), run the executable file
* In the installer, select “Desktop development with C++” and check “VC++ 2015.3 v14.00”

<!--- uncomment when adding the validator
* Install [Chocolatey](https://chocolatey.org/install) and [Emacs](https://www.gnu.org/software/emacs/) with the Windows PowerShell in Administrator mode.
```
$ Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
$ choco install emacs
```
--->

_**Mac**_
* Install [Xcode](https://developer.apple.com/download/)
* Refer here for installing ['brew'](https://docs.brew.sh/Installation) if your Mac doesn't already have it.
```
$ brew install gcc
$ brew cask install emacs
```

**_Linux_**
* [Install GCC](https://linuxize.com/post/how-to-install-gcc-compiler-on-ubuntu-18-04/) and [Emacs](https://www.gnu.org/software/emacs/) on Ubuntu
```
$ sudo apt update
$ sudo apt install build-essential
$ sudo apt-get install emacs
```

### Setting up the development environment
* Navigate to the tools/anaconda-env folder and create a conda environment from YML file – [Managing conda environment](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html)
```
$ conda env create -f environment-<platform>.yml
```
(If “pip returned an error”, then activate the half-completed conda environment and manually install libraries using --user argument in pip (eg.- “pip install zerorpc –user”)
* Activate the conda environment (If you're on Windows, use 'Anaconda Prompt') and navigate to the 'src' folder.
```
$ conda activate <created env name>
```
* Delete 'node_modules' folder and package-lock.json (if present)
* Run the following commands:
```
// for windows only
$ npm install -g node-gyp
$ npm config set python \path\to\python2.exe
$ npm config set msvs_version 2017
$ npm install
$ "./node_modules/.bin/"electron-rebuild .
$ npm start
```
**Note:** For Windows, you also need the `win-node-env` package. This should automatically have been installed as an optional dependency from the `package.json` but if it doesn't you can use the following command to add it to your project: 
```
npm install -g win-node-env
```
Note: if electron-rebuild . gives an error, try deleting the .electron-gyp folder from your user profile and try again.
* This should launch the application. You can now edit the code files in the 'src' folder and run `npm start` to see/test your changes

