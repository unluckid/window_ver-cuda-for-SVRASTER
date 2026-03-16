🚀 SVRASTER (Windows Compatibility Fixes)
This repository provides critical bug fixes and compatibility updates for the SVRASTER project to ensure successful compilation and execution on Windows environments (specifically for CUDA-based implementations using MSVC).

🛠 Fixed Issues & Enhancements
1. Trilinear Interpolation Syntax Fix
Corrected function signatures and memory access qualifiers to ensure device-side stability on Windows CUDA compilers.

[Before] (Syntax errors or missing qualifiers)

C++
forceinline device float→ void tri_interp_weight(const float3 qt, float interp_w[8])
[After]

C++
__forceinline__ __device__ void tri_interp_weight(const float3 qt, float interp_w[8]) 
{
    float wx[2] = {1.f - qt.x, qt.x};
    float wy[2] = {1.f - qt.y, qt.y};
    float wz[2] = {1.f - qt.z, qt.z};
    interp_w[0] = wx[0] * wy[0] * wz[0];
    interp_w[1] = wx[0] * wy[0] * wz[1];
    interp_w[2] = wx[0] * wy[1] * wz[0];
    interp_w[3] = wx[0] * wy[1] * wz[1];
    interp_w[4] = wx[1] * wy[0] * wz[0];
    interp_w[5] = wx[1] * wy[0] * wz[1];
    interp_w[6] = wx[1] * wy[1] * wz[0];
    interp_w[7] = wx[1] * wy[1] * wz[1];
}
2. Type Casting in utils.cu
Resolved syntax errors related to integer precision and provided explicit casting for octree rank computation compatible with Windows int64_t.

C++
const int64_t rank[8] = { 
    (int64_t)compute_order_rank(octree_path, 0),
    (int64_t)compute_order_rank(octree_path, 1),
    (int64_t)compute_order_rank(octree_path, 2),
    (int64_t)compute_order_rank(octree_path, 3),
    (int64_t)compute_order_rank(octree_path, 4),
    (int64_t)compute_order_rank(octree_path, 5),
    (int64_t)compute_order_rank(octree_path, 6),
    (int64_t)compute_order_rank(octree_path, 7)
};
3. Type Definition in preprocess.cu
Added missing uint typedef to prevent "identifier undefined" errors commonly encountered in Windows environments.

C++
typedef unsigned int uint;
4. Windows Macro Conflict (near/far)
Fixed naming conflicts where Windows headers define near and far as macros. Renamed internal variables to near_plane and far_plane for clarity and avoided macro interference.

C++
#ifdef near
#undef near
#endif
#ifdef far
#undef far
#endif

// Example: Variables renamed for clarity
float near_plane = ...; 
📜 Acknowledgements & Attribution
This project is a modified version (Windows Port) of the original SVRASTER repository developed by NVlabs (NVIDIA).

Original Project: NVlabs/svraster

Modifications by: [Your GitHub ID]

Key Changes:

Resolved Windows-specific CUDA build errors.

Fixed macro conflicts with Windows system headers.

Updated C++ syntax for MSVC compatibility.

License Notice
This repository follows the original license provided by NVIDIA CORPORATION. All rights to the original source code belong to the respective owners. These modifications are provided "as-is" to assist the community in running the project on Windows for research and educational purposes.
