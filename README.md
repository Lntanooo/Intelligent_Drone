# 具身智能挑战赛 · 智能无人机项目

## 项目简介
本仓库为“具身智能挑战赛”中的智能无人机开发项目，主要基于 **微分智飞 C5 教育机** 平台构建。项目包含无人机导航规划、雷达驱动、仿真模块、用户指令接口和运维脚本等，适用于单机与多机协同规划、真实飞行与仿真测试场景。

## 目录说明
- `Docs/`
  - 项目相关文档与说明资料。
- `ros_ws/`
  - ROS1 工作空间根目录，包含源码、launch 脚本、数据包等。
- `videos/`
  - 演示视频资源。

## ros_ws 目录结构
`ros_ws/` 是本项目的核心工作区，结构主要包括：

- `CMakeLists.txt`
  - ROS workspace 顶层构建文件。
<!-- - `LICENSE`
  - 项目许可证文件。 -->
- `README.md`
  - ROS 工作区的详细说明，包含编译、仿真和实机运行步骤。
<!-- - `rosbags/`
  - 录制的 ROS bag 数据文件，用于回放与调试。 -->
- `sh_files/`, `new_sh_files/`
  - 各类启动、测试、录制和任务触发脚本，便于快速运行仿真和实机流程。
- `src/`
  - ROS 包源码目录，主要子模块包括：
    - `diff_planner/`
      - 核心路径规划与避障算法，实现基于 EGO-Planner-v2 的差分规划，支持单机和集群飞行。
    - `livox_ros_driver2/`
      - Livox 雷达驱动和 ROS 接口。
    - `realflight_modules/`
      - 真实飞控和传感器模块集成，包括 EKF、LiDAR/视觉里程计、PX4 控制等。
    - `uav_simulator/`
      - 无人机仿真模块，用于环境模拟和算法验证。
    - `user_command/`
      - 用户命令与多点任务指令模块，支持途经点规划和返程任务。
    - `Utils/`
      - 工具辅助功能模块，如目标分配、手动接管、障碍物处理、可视化等。

## 使用建议
1. 进入 `ros_ws/` 目录。
2. 按照 `ros_ws/README.md` 中的说明完成 ROS1 环境配置与 `catkin_make` 编译。
3. 通过 `ros_ws/sh_files/` 或 `ros_ws/new_sh_files/` 中的脚本快速启动仿真、触发规划任务、录制数据或运行实机测试。

## 重点内容
- `diff_planner/` 是本项目的核心算法包，负责无人机路径规划、动态避障和轨迹优化。
- `livox_ros_driver2/` 提供 LiDAR 数据采集与 ROS 主题推送，支持真实传感器接入。
- `uav_simulator/` 提供仿真环境，可用于验证规划算法与控制逻辑。
- `user_command/` 支持用户自定义路径、预设航点和多机协作任务。

## 许可证与声明
请遵循 `ros_ws/LICENSE` 中的许可协议使用本项目代码，并参考 `ros_ws/README.md` 中关于开源软件与第三方依赖的说明。

## 反馈与贡献
欢迎阅读 `ros_ws/README.md` 中的运行说明，若需要进一步了解某个模块，请优先查看对应子目录下的 README 或 launch 配置文件。本项目参考微分智飞Diff-Planner，项目地址: https://github.com/DifferentialRobotics/Diff-Planner 。
