# PlotJuggler custom build Setup and Usage Instructions

## Table of Contents
- [Prerequisites](#prerequisites)
- [Building from Source](#building-from-source)
- [Running PlotJuggler](#running-plotjuggler)


## Prerequisites

### Ubuntu/Debian Dependencies

For Ubuntu 20.04/22.04, install the required dependencies:

```bash
sudo apt update
sudo apt -y install qtbase5-dev libqt5svg5-dev libqt5websockets5-dev \
    libqt5opengl5-dev libqt5x11extras5-dev libprotoc-dev libzmq3-dev \
    liblz4-dev libzstd-dev git cmake build-essential
```

## Building from Source

### Step 1: Create Workspace and Clone Repository

```bash
# Create workspace directory
mkdir -p ~/plotjuggler_ws
cd ~/plotjuggler_ws

# Clone PlotJuggler repository
git clone git@github.com:rekise/PlotJuggler.git -b release/3.10.11
```

### Step 2: Build PlotJuggler

```bash
# Configure the build
cmake -S src/PlotJuggler -B build/PlotJuggler -DCMAKE_INSTALL_PREFIX=install

# Build and install
cmake --build build/PlotJuggler --config RelWithDebInfo --target install
```

### Step 3: Verify Installation

The executable will be located at:
```bash
ls -la install/lib/plotjuggler
```

## Running PlotJuggler

### From Source Build

```bash
cd ~/plotjuggler_ws
./install/lib/plotjuggler/plotjuggler
```

### Add to PATH (Optional)

To run PlotJuggler from anywhere:

```bash
# Add to your ~/.bashrc or ~/.zshrc
echo 'export PATH="$HOME/plotjuggler_ws/install/lib/plotjuggler:$PATH"' >> ~/.bashrc
source ~/.bashrc

# Now you can run from anywhere
plotjuggler
```

### Creating AppImage (Linux Distribution)

```bash
cd ~/plotjuggler_ws

# Download linuxdeploy tools
wget https://github.com/linuxdeploy/linuxdeploy/releases/download/continuous/linuxdeploy-x86_64.AppImage
wget https://github.com/linuxdeploy/linuxdeploy-plugin-qt/releases/download/continuous/linuxdeploy-plugin-qt-x86_64.AppImage
chmod +x linuxdeploy*.AppImage

# Prepare AppDir
mkdir -p AppDir/usr/bin
cp -v install/lib/plotjuggler/* AppDir/usr/bin

# Get version from git
cd src/PlotJuggler
export VERSION=$(git describe --abbrev=0 --tags)
cd ../..

# Create AppImage
./linuxdeploy-x86_64.AppImage --appdir=AppDir \
    -d ./src/PlotJuggler/PlotJuggler.desktop \
    -i ./src/PlotJuggler/plotjuggler.png \
    --plugin qt --output appimage
```
