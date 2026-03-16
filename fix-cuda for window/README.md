SVRASTER (Windows Compatibility Fixes)
This repository provides critical bug fixes and compatibility updates for SVRASTER to ensure successful compilation and execution on Windows environments (specifically for CUDA-based implementations).

🛠 Fixed Issues & Enhancements
1. Trilinear Interpolation Syntax Fix
Corrected the function signature and memory access for trilinear interpolation weights to ensure device-side stability.

Original Code:

C++
// Syntax errors or missing qualifiers
forceinline device float→ void tri_interp_weight(const float3 qt, float interp_w[8])
Fixed Code:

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
Resolved syntax errors related to integer precision and explicit casting in the octree rank computation.

Fixed Code:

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
Added missing uint typedef to prevent "identifier undefined" errors on Windows compilers.

C++
typedef unsigned int uint;
4. Windows Macro Conflict (near/far)
Fixed the conflict where Windows headers define near and far as macros, which interferes with variable names in the original code. Renamed variables to near_plane for clarity.

C++
#ifdef near
#undef near
#endif
#ifdef far
#undef far
#endif

// Variables renamed from 'near' to 'near_plane'
float near_plane = ...;

## Acknowledgements & Attribution

This project is a modified version of the original **SVRASTER** repository. We would like to express our gratitude to the original authors for their contribution to the community.

* **Original Project**: [SVRASTER](https://github.com/[원본_경로]/svraster)
* **Changes Made**: 
    - Resolved Windows-specific CUDA build errors.
    - Fixed macro conflicts (e.g., `near`/`far`).
    - Updated syntax for Windows C++ compilers (MSVC).

**License Notice**: This repository follows the license of the original SVRASTER project. If the original project did not specify a license, these modifications are provided "as-is" for compatibility purposes.