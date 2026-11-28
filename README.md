# Demo_app

跨平台 C/C++ 与 Python 辅助脚本工程模板，默认适配 **Windows (MSYS2 UCRT64)** 与 **Linux (GCC/Clang)** 双端开发、CMake/Ninja 构建、VS Code 智能感知以及 GDB 断点调试。

## 目录结构

```text
.
├── .vscode/
│   ├── c_cpp_properties.json   # C/C++ 编译器与 IntelliSense 配置
│   ├── extensions.json         # 工作区推荐插件清单
│   ├── launch.json             # 跨平台 GDB 一键断点调试配置
│   └── settings.json           # 工作区编辑器与 CMake Tools 参数
├── include/                    # 公共头文件 (.h / .hpp)
├── src/                        # C/C++ 源文件 (.c / .cpp)
├── tests/                      # 单元测试代码
├── scripts/                    # Python 辅助测试与自动化脚本
├── .clang-format               # C/C++ 代码格式化规范
├── .editorconfig               # 跨编辑器缩进与文件编码规范
├── .gitattributes              # 跨平台换行符统一规则 (LF / CRLF)
├── .gitignore                  # Git 忽略规则（构建产物、Python 缓存、本地索引）
├── CMakeLists.txt              # 跨平台 CMake 构建脚本 (C17 / C++20)
└── README.md                   # 项目说明与环境配置指南
```

---

## 一、 开发环境安装与配置

### 1. Windows 平台（MSYS2 UCRT64）

1. **安装 MSYS2**：前往 [MSYS2 官网](https://www.msys2.org/) 下载安装包并安装（默认路径为 `C:\msys64`）。
2. **安装编译与调试工具链**：从 Windows 开始菜单打开 **`MSYS2 UCRT64`** 终端（注意不要选错成 `MSYS` 或 `MINGW32`），执行以下命令安装 GCC/Clang、GDB、CMake 和 Ninja：
    ```bash
    pacman -Syu
    pacman -S --needed base-devel \
        mingw-w64-ucrt-x86_64-toolchain \
        mingw-w64-ucrt-x86_64-cmake \
        mingw-w64-ucrt-x86_64-ninja \
        mingw-w64-ucrt-x86_64-clang-tools-extra
    ```
    _(注：`clang-tools-extra` 包含 `clang-format` 与 `clang-tidy`，用于代码格式化和静态检查。)_
3. **配置系统环境变量 `PATH`**：
    - 打开 Windows「系统属性 → 高级 → 环境变量 → 系统变量 → `Path`」。
    - 新建并添加 **`C:\msys64\ucrt64\bin`**，建议将其上移至其他 MinGW/Anaconda 工具链路径之前，避免同名 DLL 冲突。
    - 重启所有已打开的终端或 VS Code，运行 `gcc --version`、`gdb --version` 和 `ninja --version` 验证输出正常。

### 2. Linux 平台（Ubuntu / Debian 为例）

1. **安装基础编译与调试工具**：

    ```bash
    sudo apt update
    sudo apt install -y build-essential gdb cmake ninja-build clang-format cppcheck
    ```

    - `build-essential`：包含 `gcc`、`g++`、`make` 及标准 C/C++ 头文件。
    - `gdb`：断点调试器。
    - `cmake` & `ninja-build`：跨平台构建系统与高速构建后端。
    - `clang-format` & `cppcheck`：代码格式化与静态分析工具。

2. **（可选）网络底层开发权限配置**：如果项目涉及 Raw Socket 或 `libpcap` 抓包发包，每次重新编译后可执行以下命令赋予可执行文件网络权限，避免以 `root` 身份启动 VS Code 调试：
    ```bash
    sudo setcap cap_net_raw,cap_net_admin=eip ./build/demo_app
    ```

### 3. Python 环境（用于 `scripts/` 辅助脚本）

1. **安装 Python**：确保系统已安装 Python 3.10 及以上版本（Windows 可从官网或 `winget` 安装，Linux 可通过 `sudo apt install -y python3 python3-venv python3-pip` 安装）。
2. **创建项目独立虚拟环境**：在项目根目录下执行：

    ```bash
    # 创建虚拟环境（已被 .gitignore 自动忽略）
    python -m venv .venv

    # 激活虚拟环境
    # Windows PowerShell:
    .venv\Scripts\Activate.ps1
    # Linux / MSYS2 Bash:
    source .venv/bin/activate

    # 安装依赖（如有 requirements.txt）
    pip install -r scripts/requirements.txt
    ```

---

## 二、 VS Code 打开后的初始化配置步骤

首次使用 VS Code 打开本项目文件夹时，按以下步骤完成环境绑定：

### 1. 安装工作区推荐插件

- 打开项目后，VS Code 右下角会弹出「是否安装此仓库的推荐扩展」，点击 **安装** 即可。
- 若未弹窗，按 `Ctrl + Shift + X` 打开扩展面板，在搜索框输入 **`@recommended`**，安装「工作区推荐」下的全部插件：
    - **C/C++** (`ms-vscode.cpptools`)：代码补全、跳转与 GDB 调试支持。
    - **CMake Tools** (`ms-vscode.cmake-tools`)：CMake 项目自动配置、目标管理与构建。
    - **Python** (`ms-python.python`)：Python 脚本运行与调试支持。
    - **EditorConfig for VS Code** (`editorconfig.editorconfig`)：自动应用 `.editorconfig` 缩进与换行规则。

### 2. 选择 CMake 编译器工具包（Kit）

1. 按 `Ctrl + Shift + P` 打开命令面板，输入并执行 **`CMake: Select a Kit`**（选择工具包）。
2. 根据当前操作系统选择对应编译器：
    - **Windows**：选择 **`GCC 14.x.x x86_64-w64-mingw32 (ucrt64)`**（路径指向 `C:\msys64\ucrt64\bin\gcc.exe`）。_注意：不要选 `Visual Studio` 或 `Anaconda` 自带的 MinGW。_
    - **Linux**：选择 **`GCC x.x.x x86_64-linux-gnu`**（或 `Clang`）。
3. 选择后，CMake Tools 会自动在后台执行配置并在项目根目录生成 `build/` 文件夹及 `build/compile_commands.json`。

### 3. 确认构建变体（Build Variant）与生成目标

- 查看 VS Code **底部状态栏**（或左侧边栏的「CMake」图标面板）：
    1. **构建变体**：点击 `CMake: [Unspecified]` 或当前模式，切换为 **`Debug`**（带 `-g -O0` 调试符号，日常开发与断点调试必选；发布性能测试时切换为 `Release`）。
    2. **生成与调试目标**：确认构建目标（Build Target）与启动目标（Launch Target）均已选中 **`demo_app`**。

### 4. 配置 Python 解释器（如果编写辅助脚本）

1. 打开 `scripts/` 下的任意 `.py` 文件。
2. 按 `Ctrl + Shift + P` 运行 **`Python: Select Interpreter`**（选择解释器），选中当前项目目录下的 **`.venv`** 虚拟环境路径。

### 5. 一键编译与断点调试

- **纯编译**：按 `F7`（或点击底部状态栏的 **`生成 / Build`** 按钮）。
- **断点调试**：
    1. 在 `src/main.c` 代码行号左侧点击添加红色断点。
    2. 按 `Ctrl + Shift + D` 切换到「运行和调试」面板，确认顶部下拉框选中 **`CMake GDB Debug`**。
    3. 按 **`F5`**（或点击底部状态栏的小虫子图标），VS Code 会自动增量编译最新代码并停在断点处。

---

## 三、 命令行构建与静态检查（可选）

脱离 VS Code 界面时，Windows（MSYS2 UCRT64 终端）与 Linux 终端使用完全一致的命令：

```bash
# 1. 配置工程（默认 Debug 模式，并导出 compile_commands.json）
cmake -B build -G Ninja

# 2. 编译项目
cmake --build build

# 3. 运行程序
./build/demo_app.exe    # Windows
./build/demo_app        # Linux

# 4. 使用 Cppcheck 执行全项目静态代码检查（依赖 compile_commands.json）
cppcheck --project=build/compile_commands.json --enable=warning,style,performance,portability
```

---

## 四、 常见问题排查

- **Windows 调试时直接退出（退出码 `0xc0000135` 或 `0xc0000139`）**：
  通常是因为找不到 `C:\msys64\ucrt64\bin` 下的 `libstdc++-6.dll` 等运行库，或加载了其他软件目录里的旧版同名 DLL。确认 `.vscode/launch.json` 的 `windows.environment` 中已将 `C:\msys64\ucrt64\bin` 置于 `PATH` 最前方。
- **新增 `.c` / `.cpp` 文件后编译未生效**：
  `CMakeLists.txt` 已开启 `CONFIGURE_DEPENDS`，通常会自动触发重新扫描；如遇缓存异常，可在 VS Code 命令面板执行 **`CMake: Delete Cache and Reconfigure`** 刷新构建目录。
