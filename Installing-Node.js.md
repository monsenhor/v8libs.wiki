# Installing and Running Node

JavaScript originally runs in a Web Browser like Chrome, as it uses the V8 engine. As a good option, we recommend using Firefox, based on the SpiderMonkey engine. Both are capable to process the current version of ECMAScript. 

Currently, JavaScript is a general-purpose computer language, able to run on servers, and to develop apps for any device, Desktop, and IoT. Node.js runs standalone programs.

## Node version

The best way to install and control the Node version in your machine and be able to choose what to use on each project is using the __nvm__ tool. Use the setup below to have it:

To install or update __nvm__, you should run the install script. To do that, you may either download and run the script manually, or use the following cURL or Wget command:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash
```
```bash
wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.38.0/install.sh | bash
```


Running either of the above commands downloads a script and runs it. The script clones the nvm repository to `~/.nvm`, and attempts to add the source lines from the snippet below to the correct profile file (`~/.bash_profile, ~/.zshrc, ~/.profile, or ~/.bashrc`).

```bash
export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # This loads nvm
```
Note: nvm also supports Windows in some cases. It should work through WSL (Windows Subsystem for Linux) depending on the version of WSL. It should also work with GitBash (MSYS) or Cygwin. Otherwise, for Windows, a few alternatives exist, which are neither supported nor developed by us:
* nvm-windows
* nodist
* nvs

## Libraries and Packages: npm

Always when working with Node, you will need to install libraries and packages, locally or globally. Use __npm__, a package manager.

### Debian based Linux

In a Debian box installing Node.js can be done with apt

```bash
$ apt install -y nodejs
$ apt install -y npm
```
### Windows, Mac, etc

If you use Windows, macOS or other Linux distributions visit the download page below:

[https://nodejs.org/en/download/](https://nodejs.org/en/download/)

## Other tools

In the Node workbench, it's always necessary other tools, like source code managers, unit test frameworks, building tools, lint tools, profilers, bootstraps, and frameworks for back-end and front-end. See the next chapters to learn more.
