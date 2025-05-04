# Setting Up VS Code for ROS 2

See https://picknik.ai/vscode/docker/ros2/2024/01/23/ROS2-and-VSCode.html#working-in-c

For the source install in `jazzy_ws` and `jazzy_extras_ws` in workspace `.vscode/c_cpp_properties.json`:

```json
{
    "configurations": [
        {
            "name": "ROS2",
            "includePath": [
                "${workspaceFolder}/**",
                "~/.local/opt/ros/jazzy_ws/install/**/include/**",
                "~/.local/opt/ros/jazzy_extras_ws/install/**/include/**",
                "~/ros2ws/install/include/**"
            ],
            "defines": [],
            "compilerPath": "/usr/bin/gcc",
            "cStandard": "gnu11",
            "cppStandard": "c++17",
            "intelliSenseMode": "linux-gcc-arm64"
        }
    ],
    "version": 4
}
```

For a binary install in workspace `.vscode/c_cpp_properties.json`, retaining the basic `Linux` profile:

```JSON
{
    "configurations": [
        {
            "name": "Linux",
            "includePath": [
                "${workspaceFolder}/**"
            ],
            "defines": [],
            "compilerPath": "/usr/bin/clang",
            "cStandard": "c17",
            "cppStandard": "c++17",
            "intelliSenseMode": "linux-clang-x64"
        },
        {
            "name": "ROS2",
            "includePath": [
                "${workspaceFolder}/**",
                "/opt/ros/jazzy/**/include/**",
                "~/rosws/build/**/include/**"
            ],
            "defines": [],
            "compilerPath": "/usr/bin/gcc",
            "cStandard": "gnu11",
            "cppStandard": "c++17",
            "intelliSenseMode": "gcc-x64"
        }
    ],
    "version": 4
}
```

See https://code.visualstudio.com/docs/cpp/configure-intellisense for intelliSenseMode