# Managing ROS 2 Jazzy Installed From Source

## Base Installation

```
mkdir -p ~/.local/opt/ros/jazzy_ws/src
cd ~/.local/opt/ros/jazzy_ws
```

Then follow source instructions in that workspace:

https://docs.ros.org/en/jazzy/Installation/Alternatives/Ubuntu-Development-Setup.html#

## Obtaining and Building Further Dependencies

The lack of binary packages makes `rosdep` dependency management more complex. Key packages like `ros2_control`, `ros2_controllers`, `moveit` and so on won't be available, so they also need to be built from source.

There are a couple of useful commands to help discover the packages that are required. To get the names of what WOULD be APT packages, use:

```
rosdep install --from-paths src --ignore-src -r -y --simulate
```

This is useful because it clearly articulates the top-level ROS dependencies. However, these are release binary names, not the exact names of the source packages. To get those, use:

```
 rosdep keys --from-paths src --ignore-src -r -y
```

Comparing the two outputs will give a list of things that may be or probably are APT-installable (the non-ROS packages) and the actual names of packages that need to be installed from source (the ROS packages).

### Chained Extras Workspace

Instead of adding external deps to my `~/ros2ws` workspace or the `~/.local/opt/ros/jazzy_ws` core ROS 2 workspace, I'm going to make another for external packages that I need but I don't intend to develop:

```
mkdir -p ~/.local/opt/ros/jazzy_extras_ws/src
```

Then 

```
cd ~/.local/opt/ros/jazzy_extras_ws
vcs import < ~/dz_rpi_config/ros2_extras.repos
```
### Example 

The full list of packages I need for `ros2_canopen` is as follows:

```
(jazzy) dan@computer:~/ros2ws$ rosdep keys --from-paths src --ignore-src -r -y
diagnostic_updater << https://github.com/ros/diagnostics
git                << system
controller_manager << https://github.com/ros-controls/ros2_control.git
realtime_tools     << https://github.com/ros-controls/realtime_tools.git
autoconf           << system
python3-empy       << system
libtool            << system
automake           << system
forward_command_controller << https://github.com/ros-controls/ros2_controllers.git
ros2_control_test_assets << https://github.com/ros-controls/ros2_control.git
controller_interface << https://github.com/ros-controls/ros2_control.git
hardware_interface << https://github.com/ros-controls/ros2_control.git
joint_state_broadcaster << https://github.com/ros-controls/ros2_controllers.git
xacro                   << https://github.com/ros/xacro.git (ros2 branch)
python3-yaml            << system
joint_trajectory_controller << https://github.com/ros-controls/ros2_controllers.git
boost                     << system
```

## 🐛Debugging

### ROS APT Sources

Adding the ROS APT sources doesn't work because `$UBUNTU_CODENAME` does not exist on Debian Bookworm/Raspbian.

For now just making `bookworm` explicit:

```
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http
://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo bookworm) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
```

### Locale 

Only generating en_GB:

```
dan@computer:~ $ sudo locale-gen en_US en_US.UTF-8
Generating locales (this might take a while)...
  en_GB.UTF-8... done
```

So I'm going with 

```
sudo locale-gen en_GB en_GB.UTF-8
sudo update-locale LC_ALL=en_GB.UTF-8 LANG=en_GB.UTF-8
export LANG=en_GB.UTF-8
```

Says in the instructions:

> We test with the following settings. However, it should be fine if you’re using a different UTF-8 supported locale.

### Missing Tools

For whatever reason, maybe the locale settings I was missing:

```
sudo apt update
sudo apt install python3-rosdep \
python3-vcstool \
ros-dev-tools \
-y
```

💡 I went back and ran [this step](https://docs.ros.org/en/jazzy/Installation/Alternatives/Ubuntu-Development-Setup.html#install-development-tools) just in case.