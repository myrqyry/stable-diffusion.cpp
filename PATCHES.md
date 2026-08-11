# Patches

Base upstream: leejet/stable-diffusion.cpp@e31a86ce

Android compatibility patches:
1. Route vkGetPhysicalDeviceFeatures2 through the Vulkan dispatcher.
2. Link SPIRV-Headers::SPIRV-Headers for Vulkan-Hpp.

No behavioral/model changes.
