# Installation 

To begin, it is necessary to have Git installed.

## Git Installation

### Linux

You can install Git on Linux using the following command:

```bash
sudo apt install git-all
```
### Mac OS
The easiest method is to install the Xcode Command Line Tools.

## Frontend Installation 
### Installing Visual Studio Code

Install [Visual Studio Code](https://code.visualstudio.com/) on your system.

### Installing the Volar Extension for VS Code

Install the [Volar extension](https://marketplace.visualstudio.com/items?itemName=Vue.volar) for Visual Studio Code. This extension is useful for Vue.js development.

### Installing pnpm

It is necessary to install pnpm using a standalone script, you can install using curl with the following command:

```bash
curl -fsSL https://get.pnpm.io/install.sh | sh -
```
If you do not have curl installed, you can use wget:

```bash
wget -qO- https://get.pnpm.io/install.sh | sh -
```

### Installing Node.js
To begin, make sure you have the latest stable version of Node.js (LTS) installed on your machine with: 
```
node --version
```
If it's not already installed, you can use PNPM with the following command:

```bash
pnpm env use --global lts
```
This command ensures that the latest LTS version of Node.js is globally set up using PNPM.

## Backend Installation
You will need either of the following IDEs:

- **Visual Studio Community 2022** with the following workloads/components: "Azure development", "ASP.NET and web development", "Git for Windows."

  [Download Visual Studio Community 2022](https://visualstudio.microsoft.com/vs/)

- **JetBrains Rider**. 

  [Download JetBrains Rider](https://www.jetbrains.com/rider/)

Choose the appropriate IDE based on your preferences and needs.

### Installing .NET 8.0

For **Linux**, choose the version that corresponds to your system, often x64. For example, execute the following command:

```bash
mkdir -p $HOME/dotnet && tar zxf dotnet-sdk-8.0.100-rc.2.23502.2-linux-x64.tar.gz -C $HOME/dotnet
```

Add the following lines often to ~/.bashrc:

```bash
export DOTNET_ROOT=$HOME/dotnet
export PATH=$PATH:$HOME/dotnet
```

Then refresh the ~/.bashrc by executing the following command in your terminal:
```bash
source ~/.bashrc
```

To verify the installation, execute the following command:

```bash
dotnet --version
```
This command will display the installed version of the .NET SDK. If the installation was successful, you should see the version number printed in the terminal.

For **macOS**, simply run the installer available at the following link: [https://dotnet.microsoft.com/en-us/download/dotnet/8.0](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) based on your system.

## CI/CD Tool Installation
### Nuke
It is necessary to have .NET 8 installed beforehand and simply run the following command:

```bash
dotnet tool install Nuke.GlobalTool --global
```

### Pulumi

For Linux, simply execute the following command:
```bash
curl -fsSL https://get.pulumi.com | sh
```
For Mac, use this command:
```bash
brew install pulumi/tap/pulumi
```

Finally, to verify the installation, run:
```bash
pulumi version
```


# Setup the project 
To fetch the project sources, simply clone the [repository](https://github.com/Mentoring-Bordeaux/AutonomousCars) using the following command:
```bash
git clone git@github.com:Mentoring-Bordeaux/AutonomousCars.git
```

## Setup Frontend and VS Code 
Open the 'front' directory of the project using Visual Studio Code. Then, in the 'Extensions' tab, type '@builtin'. Next, disable TypeScript and JavaScript for this workspace.

In the 'front' directory, execute the following command to install the Nuxt CLI:

```bash
pnpm i -g nuxi
```

You can verify that the frontend is working by running the following command:

```bash
pnpm dev
```

## Setup Backend
Open the Rider editor, edit the project configuration, and in the 'Runtime' tab, specify the installation location of dotnet. Following the instructions, the path should appear as follows:

```plaintext
/home/username/dotnet/dotnet
```

To launch the API, you can execute the 'main' method of `src/api/AutonomousCars.Api/Program.cs``. To build the project, simply use the following command :

```bash
nuke
```

## Setup the emulator 
Currently, in order to broadcast positions, you need to configure `/home/victor/Documents/Cours/3a/projet_gl/AutonomousCars/src/emulator/Properties\lauchSettings.json` with the path to the correct key and certificate:
```bash 
        "MQTT_CERT_FILE": "path_to_the_cert/car01.pem",
        "MQTT_KEY_FILE": "path_to_the_key/car01.key"
```


Another way to emulate multiple cars is to configure the car01.env and car02.env files. Simply execute the following commands in src/emulator afterward:

```bash
dotnet build 
./bin/Debug/net8.0/AutonomousCars.Emulator --envFile=car01.env
```
And in another terminal:
```bash 
./bin/Debug/net8.0/AutonomousCars.Emulator --envFile=car02.env
```