# Building DisasterServer 1101-oss on Android

This guide explains how to compile **DisasterServer (1101-oss)** on Android using **Termux**.

(made by [@FakerNull0](https://github.com/FakerNull0))

## Requirements

Install the required packages:

```bash
pkg update
pkg upgrade

pkg install git cmake clang make
```

Check the installed versions:

```bash
clang --version
cmake --version
```

## Clone the Repository

Clone the `1101-oss` branch:

```bash
git clone -b 1101-oss https://github.com/AX88M2/DisasterServer.git
cd DisasterServer
```

## Fix the Android CMake Check

Open the main `CMakeLists.txt`:

```bash
nano CMakeLists.txt
```

Find:

```cmake
if(ANDROID)
```

Replace it with:

```cmake
if(BUILD_ANDROID)
```

Do this for **both occurrences** in the file.

This allows the project to distinguish between building natively on Android and building the Android shared library.

## Configure the Build

Create the build directory:

```bash
rm -rf build_server

cmake -S . -B build_server \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_ANDROID=OFF \
  -DDYLIB=OFF \
  -DBUILD_UI=OFF
```

## Compile

Build the server using all available CPU cores:

```bash
cmake --build build_server -j$(nproc)
```

After a successful build, the executable will be located at:

```text
build_server/disasterserver/DisasterServer
```

## Run the Server

Start the server:

```bash
./build_server/disasterserver/DisasterServer
```

The server uses port **8606** by default.

## Keeping the Server Running

Android may terminate background processes. `termux-wake-lock` can help prevent the device from entering a state that stops the process:

```bash
termux-wake-lock
```

For longer sessions, `tmux` can also be used:

```bash
pkg install tmux
```

Start a session:

```bash
tmux
```

Then run the server:

```bash
cd ~/DisasterServer
./build_server/disasterserver/DisasterServer
```

Detach from the session with:

```text
Ctrl+B
D
```

Reattach later with:

```bash
tmux attach
```

## Configuration Files

The server configuration files are located in the repository root:

```text
Config.json
Timeouts.json
Bans.json
Operators.json
```

Edit them before starting the server if you need to change the server configuration.

## Troubleshooting

### `RAssert(server->host != NULL)`

If the server crashes with an error similar to:

```text
RAssert(server->host != NULL)
```

there may already be another instance of `DisasterServer` running.

Check for running processes:

```bash
ps -A | grep DisasterServer
```

Terminate existing instances:

```bash
pkill DisasterServer
```

Then start the server again:

```bash
./build_server/disasterserver/DisasterServer
```
