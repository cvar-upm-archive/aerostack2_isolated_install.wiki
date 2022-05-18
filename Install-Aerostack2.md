# Aerostack2 Installation

## License agreement

Before the installation, you must [read and accept the conditions defined by the software license](https://github.com/aerostack/install/wiki/License)

## Previous dependencies
Make sure to have installed ROS2 via Debian Packages [[Foxy]](https://docs.ros.org/en/foxy/Installation/Ubuntu-Install-Debians.html).

## Installation
- Create a AS2 workspace:
```
mkdir -p ${HOME}/aerostack2_ws/src/ && cd ${HOME}/aerostack2_ws/src/
```
- Clone AS2 repository:
```
git clone https://github.com/aerostack2-developers/aerostack2.git
```
- Run AS2 installer:
```
cd aerostack2/installers && chmod +x * && ./setup_aerostack2.bash
```