# Setting Up VS Code for ROS 2

See https://picknik.ai/vscode/docker/ros2/2024/01/23/ROS2-and-VSCode.html#working-in-c

For the source install in `jazzy_ws` and `jazzy_extras_ws`:

```json
{
    "configurations": [
        {
            "name": "Linux",
            "includePath": [
                "${workspaceFolder}/**",
                "~/.local/opt/ros/jazzy_ws/install/**/include/**",
                "~/.local/opt/ros/jazzy_extras_ws/install/**/include/**",
                "~/ros2ws/install/include/**"
            ],
            "defines": [],
            "compilerPath": "/usr/bin/clang-14",
            "cStandard": "c17",
            "cppStandard": "c++14",
            "intelliSenseMode": "linux-clang-arm64"
        }
    ],
    "version": 4
}
```