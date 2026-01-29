cmake_minimum_required(VERSION 3.27)
project(Starter CXX)


build_application(
    SOURCES
    application.cpp

    PACKAGES
    glfw3
    Vulkan
    glm
    stb
    vulkan-cpp

    LINK_PACKAGES
    glfw
    Vulkan::Vulkan
    glm::glm
    stb::stb
    vulkan-cpp
)
