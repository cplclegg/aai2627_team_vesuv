project(
    'AAI WS2627 Team Vesuv',
    'cpp',
    default_options : [
        'cpp_std=c++23',
        'warning_level=3'
        ]
)

deps = [
    dependency('glfw3'),
    dependency('xrandr'),
    dependency('x11'),
    dependency('xxf86vm'),
    dependency('vulkan'),
    dependency('xi'),
]

headers = [
    'src/util/stb_image.h',           ## header only
    'src/util/VulkanUtils.hpp',       ## header only
    'src/util/VulkanBufferFlags.hpp', ## header only
    'src/core/VulkanBuffer.hpp',
    'src/core/VulkanMemory.hpp',
    'src/core/VulkanImage.hpp',
]

sources = [
    'src/core/VulkanBuffer.cpp',
    'src/core/VulkanMemory.cpp',
    'src/core/VulkanImage.cpp',
    'src/app/VulkanApplication.cpp',
    'src/main.cpp',
]

## Shader compilation below
## spir-v will be output to the build directory set up with command `meson setup builddir`
## file path to shader code will thus be 'builddir/shadername.[vert|frag|comp|geom|tesc|tese].spv'
## make sure working directory for application execution is parent of builddir

glslang = find_program('glslangValidator')
## actual name for shader files must obviously be inserted once known
shader_sources = [
    'placeholder.vert',
    'placeholder.frag',
##    'placeholder.comp',
]

foreach shader : shader_sources
    custom_target(
        shader + '.spv',
        input: 'src/shaders/' + shader,
        output: shader + '.spv',
        command: [glslang, '-V', '-o', '@OUTPUT@', '@INPUT@'],
        build_by_default: true
    )
endforeach

ProjectTeamVesuv = executable(
    'ProjectTeamVesuv',
    'src/main.cpp',
    sources,
    headers,
    dependencies: deps
)
