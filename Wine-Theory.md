## Wine-3dfx Passthrough theory

If you have read this, you may or may not have used wine binaries from kjliew. If you said about "its modified" your correct. The reason i created this is because some people to see the source code of it and wanted to compile it for themselves.

I had hopes that QEMU-3dfx will be an alternative to passthrough and Virtio, but it's limited to 32-bit and is used for gaming in 90s to early 2000s (̶a̶n̶d̶ ̶p̶l̶a̶y̶ ̶V̶a̶l̶k̶y̶r̶i̶a̶ ̶C̶h̶r̶o̶n̶i̶c̶l̶e̶s̶ ̶i̶n̶ ̶W̶i̶n̶d̶o̶w̶s̶ ̶7̶ )̶

After reading countless posts on the internet, I have a theory.

**OpenGL Wrapper to WineD3D**

This theory is that the wine wrapper calls from `opengl32.dll`, It works because WineD3D works (with powerpoint FPS) but if used with the vanilla Wine binaries especially latest versions causes one of the problems

WineD3D 1.87-1.9.7: Crash to desktop

WineD3D 2.0.5-5.0.5: `GP3.exe Entry point not found - The procedure entry point D3DKMTCreateDCFromMemory could not be located in the dynamic link library gdi32.dIl.`

WineD3D 6.0.5: `GP3.exe Unable to locate component - This application has failed to start because ucrtbase.dll was not found. Re-installing the application may fix this problem.`

"why does it not work?"
Because dependencies, Even if you copied the dependencies it still don't work, worst case scenario, it crashes QEMU.

This means that kjliew modified the binaries that removes the dependencies.

This leaves the other question, "how does it work?" Simple, kjliew added a small code in wine source code presumably in `wined3d.dll` and possibly the other dlls that calls to that dlls with some modifications.

Here is a simplified example of running DirectX 9 game calling to mesapt.

```
                      Guest Machine                    |          Host Machine
DX9 Game -> d3d9.dll -> wined3d.dll ->  opengl32.dll -> | -> mesapt -> QEMU -> GPU
                                                       |  
```
I tried reverse engineering it, but I don't know what OpenGL stuff works so it definitely does'nt work so I gave up and used Looking Glass instead.

Here is my dumb example code if you wanted to compile it on your own (its hard tho)

`passthough.c` for wined3d.dll
```
// Wine-3dfx Passthough
#include "config.h"
#include "wine/port.h"
#include "wine/wined3d.h"
#include "GL/gl.h"

#define INLINE inline
#define PT_CALL __stdcall
#define COMPACT __attribute__((optimize("Os")))
#define COMPACT_FRAME COMPACT \
    __attribute__((target("no-sse2"))) \
    __attribute__((optimize("-fno-omit-frame-pointer")))
#define LOG_NAME "C:\\WRAPGL32.LOG"
#define TRACE_PNAME(p) \
    if ((logpname[p>>3] & (1<<(p%8))) == 0) { \
        logpname[p>>3] |= (1<<(p%8)); \
        char str[255]; wsprintf(str, "%s() %04X\n", __func__ , p); OutputDebugString(str); \
    }

#ifdef DEBUG_GLSTUB
static FILE *logfp = NULL;
#define DPRINTF(fmt, ...) \
    do {fprintf(logfp, "glwrap: " fmt "\n" , ## __VA_ARGS__); } while(0)
#define DPRINTF_COND(cond, fmt, ...) \
    if (cond) {fprintf(logfp, "glwrap: " fmt "\n" , ## __VA_ARGS__); }
#endif

#define MESAVER 0x320
#define WINE_VERSION "Wine-3dfx 1.8.7"

// Static string containing the build time, date, and Wine version
static const char build_info[] __attribute__((used)) = 
    "Build time: " __TIME__ " " __DATE__ " | " WINE_VERSION;

const char *rev_ptr = rev_;

// Example function using the build_info
void print_build_info()
{
    printf("%s\n", build_info);
}

// Wrapper function for glClear
void WINAPI passthru_glClear(GLbitfield mask)
{
    // Call Wine's implementation of glClear
    wine_glClear(mask);
}

// Initialize the passthrough
BOOL wined3d_passthru(const struct wined3d_gl_info *gl_info)
{
    if (gl_info->supported[ARB_SYNC] || gl_info->supported[NV_FENCE] || gl_info->supported[APPLE_FENCE])
    {
        // Replace the OpenGL function pointers with our passthrough functions
        gl_info->gl_ops.gl.p_glClear = passthru_glClear;
        return TRUE;
    }
    return FALSE;
}

static void FiniMesaPTMMBase(PDRVFUNC pDrv)
{
    pDrv->UnmapLinear((FxU32)mbufo, MBUFO_SIZE);
    pDrv->UnmapLinear((FxU32)ptm, PAGE_SIZE);
}

// Example of another OpenGL function wrapper
void PT_CALL glClearColor(GLfloat red, GLfloat green, GLfloat blue, GLfloat alpha)
{
    wine_glClearColor(red, green, blue, alpha);
}

// Initialize other passthrough functions as needed
BOOL wined3d_passthru_init(const struct wined3d_gl_info *gl_info)
{
    if (wined3d_passthru(gl_info))
    {
        gl_info->gl_ops.gl.p_glClearColor = glClearColor;
        // Add more function replacements as needed
        return TRUE;
    }
    return FALSE;
}
```
  
hope someone make it work...

Credits
1. https://msfn.org/board/topic/183296-compiling-newer-wined3d-for-98se-andor-xp
