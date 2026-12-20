cmake_minimum_required(VERSION 3.10)

project(OpenGL_Renderer)

# Export compilation database for clangd
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

include_directories(include)

link_directories(lib)

set(SOURCE_FILES
    src/main.cpp
    src/glad.c
)

# Add this near the end of your CMakeLists.txt
file(COPY ${CMAKE_SOURCE_DIR}/shaders DESTINATION ${CMAKE_BINARY_DIR})

add_executable(${PROJECT_NAME} ${SOURCE_FILES})

target_link_libraries(${PROJECT_NAME}
    SDL3
    opengl32
)
