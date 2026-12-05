cmake_minimum_required(VERSION 3.20)
project(PhysicsWithOpenGL LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(OpenGL REQUIRED)
find_package(glfw3 REQUIRED)
find_package(Freetype REQUIRED)

add_executable(PhysicsWithOpenGL
    src/main.cpp
    src/Engine.cpp
    src/Scene.cpp
    src/Scene_Menu.cpp
    src/BlackHole2D.cpp
    src/BlackHole3D.cpp
    src/Camera.cpp
    src/Renderer.cpp
    src/texture.cpp

    src/vendor/glad.c

    src/vendor/imGui/imgui.cpp
    src/vendor/imGui/imgui_draw.cpp
    src/vendor/imGui/imgui_tables.cpp
    src/vendor/imGui/imgui_widgets.cpp
    src/vendor/imGui/imgui_impl_glfw.cpp
    src/vendor/imGui/imgui_impl_opengl3.cpp
)

target_include_directories(PhysicsWithOpenGL PRIVATE
    src
    src/vendor/imGui
    dependencies/GLAD/include
)

target_compile_options(PhysicsWithOpenGL PRIVATE
    -idirafter ${CMAKE_SOURCE_DIR}/dependencies/GLFW/include
)

target_link_libraries(PhysicsWithOpenGL PRIVATE
    glfw
    OpenGL::GL
    Freetype::Freetype
    ${CMAKE_DL_LIBS}
    m
)
