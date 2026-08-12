# Patches

Base upstream: leejet/stable-diffusion.cpp@e31a86ce

Android compatibility patches:
1. Route vkGetPhysicalDeviceFeatures2 through the Vulkan dispatcher.
2. Link SPIRV-Headers::SPIRV-Headers for Vulkan-Hpp.
3. Fall back to FetchContent for SPIRV-Headers when no Vulkan SDK is installed.
4. Allow Android builds to provide Vulkan-Hpp headers from a merged include tree.

No behavioral/model changes. The Android fallback is needed because the NDK
ships Vulkan C headers and glslc, but not a Vulkan SDK CMake package or Vulkan-Hpp.
