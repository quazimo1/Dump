---
title: "Display Driver Basics: What Happens on a Page Flip"
description: "A high-level look at what happens when a game or application presents a frame to the display."
pubDate: 2026-03-28
tags: ["graphics", "drivers", "intel", "learning"]
draft: false
---

## The Page Flip

When a game calls `Present()` or `SwapBuffers()`, a lot happens before you see the new frame:

```
Application → Compositor → Driver → Display Controller → Panel
```

## Key Concepts

### Framebuffers

The screen memory is divided into buffers:
- **Front buffer**: Currently being scanned out to display
- **Back buffer**: Being rendered to by the GPU
- **Extra buffers**: For triple buffering, compositor, etc.

### The Flip Operation

A "page flip" doesn't copy pixels – it changes which buffer the display controller reads from:

```c
// Simplified conceptual code
void page_flip(struct drm_device *dev, uint32_t fb_id) {
    // 1. Wait for vblank (to avoid tearing)
    wait_for_vblank(dev);
    
    // 2. Update the display controller's framebuffer pointer
    dev->primary->fb = get_framebuffer(fb_id);
    
    // 3. Arm the flip for next vblank
    arm_flip(dev, fb_id);
}
```

### Vblank and Tearing

- **Vblank**: Vertical blanking interval between frames
- **Tearing**: When flip happens mid-scanout
- **Solution**: Flip only during vblank

## Why This Matters

Understanding page flips helps with:
- Debugging display issues
- Optimizing game performance
- Understanding latency in the graphics pipeline

---

*Simplified for learning. Actual driver code is more complex!*
