cmake_minimum_required(VERSION 3.20)

project(demo_app
    VERSION 0.1.0
    DESCRIPTION "Cross-platform C/C++ project demo"
    LANGUAGES C CXX
)

# 1. 导出 compile_commands.json（供 clangd 进行精准跳转与诊断）
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# 2. 禁止在源码根目录直接执行构建，防止污染仓库
if(CMAKE_SOURCE_DIR STREQUAL CMAKE_BINARY_DIR)
    message(FATAL_ERROR "In-source builds are not allowed. Use: cmake -B build")
endif()

# 3. 统一 C / C++ 编译标准
set(CMAKE_C_STANDARD 17)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)        # 如需使用 GNU/POSIX 扩展特性可改为 ON

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# 4. 单配置生成器（Ninja / Unix Makefiles）默认设为 Debug 模式（带 -g 参数）
if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
    set(CMAKE_BUILD_TYPE Debug CACHE STRING "Build type" FORCE)
endif()

# 5. 添加可执行目标与源码（工程规模扩大后建议改为显式列出源文件）
file(GLOB_RECURSE PROJECT_SOURCES CONFIGURE_DEPENDS
    "${CMAKE_CURRENT_SOURCE_DIR}/src/*.c"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/*.cpp"
)

add_executable(${PROJECT_NAME} ${PROJECT_SOURCES})

# 头文件搜索路径
target_include_directories(${PROJECT_NAME} PRIVATE
    "${CMAKE_CURRENT_SOURCE_DIR}/include"
)

# 6. 跨平台编译警告配置（MSYS2 GCC/Clang 与 Linux GCC/Clang 通用）
if(CMAKE_C_COMPILER_ID MATCHES "GNU|Clang")
    target_compile_options(${PROJECT_NAME} PRIVATE
        -Wall
        -Wextra
        -Wpedantic
        $<$<CONFIG:Debug>:-g -O0>
        $<$<CONFIG:Release>:-O2 -DNDEBUG>
    )
endif()

# 7. 平台差异化系统库与宏定义
if(WIN32)
    target_compile_definitions(${PROJECT_NAME} PRIVATE
        WIN32_LEAN_AND_MEAN
        NOMINMAX
    )
    # Windows 网络或系统接口常用库（按需保留或删除）
    target_link_libraries(${PROJECT_NAME} PRIVATE
        ws2_32
    )
elseif(UNIX AND NOT APPLE)
    find_package(Threads REQUIRED)
    target_link_libraries(${PROJECT_NAME} PRIVATE
        Threads::Threads
    )
endif()
