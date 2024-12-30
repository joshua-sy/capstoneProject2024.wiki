You will need dotnet 8 to run the backend.

# Requirements to run the backend locally
Dotnet 8

SVF with release build. After cloning SVF and running the build command, place the SVF folder under the API folder. To setup and run the build SVF, refer to the following setup guide https://github.com/svf-tools/SVF/wiki/Setup-Guide#getting-started and we recommend building SVF with cmake

# Downloading dotnet 8 on Linux
Note: the following commands assumes that you are running the backend in a ubuntu environment.
Go to this website
```
https://dotnet.microsoft.com/en-us/download/dotnet/8.0
```

Download sdk for dotnet 8.0. Click on x64 for binaries if using x64 architecture. Click arm64 if running on M-series macbook. This should automatically download the binary as a tar file.
```
cd Downloads
```
Go into downloads and run the following commands. (These commands were taken from the download page)

```
mkdir -p $HOME/dotnet && tar zxf dotnet-sdk-8.0.402-linux-x64.tar.gz -C $HOME/dotnet
export DOTNET_ROOT=$HOME/dotnet
export PATH=$PATH:$HOME/dotnet
```

Run the 2 export commands every time you open up a new terminal session. You could also edit the your shell profile to permanently add the commands. 

# How to run backend locally
Go into api folder
```
cd api
```

Run dotnet run
```
dotnet run
```

