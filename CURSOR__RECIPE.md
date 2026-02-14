# Recipe: Android 16 Fluid Morphing Cursor Follower

This guide contains the complete blueprint for building a high-end, multi-directional morphing cursor follower with a fluid trail, inspired by Android 16's interaction design.

## 1. Prerequisites & Dependencies

To build this effect, you need a React-based environment (like Next.js) and the following library:

*   **framer-motion**: For high-performance physics-based animations, spring logic, and velocity tracking.

```bash
npm install framer-motion
```

## 2. Core Technical Concepts

### A. Spring Physics (`useSpring`)
Instead of rigid linear movements, we use springs. This creates the "floaty" lag. By varying `stiffness` and `damping` across multiple segments, we create an elastic "chase" effect.

### B. Velocity Mapping (`useVelocity` + `useTransform`)
The "life" of the cursor comes from speed. We track the velocity of each segment and map it to:
*   **Scale**: The segment "bulges" as it moves faster.
*   **Independent X/Y Stretch**: High horizontal speed stretches `scaleX`; high vertical speed stretches `scaleY`.
*   **Rotation**: The segment rotates to face its current movement vector.

### C. Color Inversion (`backdrop-invert`)
To ensure the cursor works over any background, we use `backdrop-filter: invert(1)`. This flips the colors of everything underneath (text, images, widgets) with 100% clarity.

## 3. Component Architecture

The system is split into two parts:
1.  **Lead Component**: Manages global mouse tracking and coordinates the trail segments.
2.  **Segment Component**: An individual "blob" that calculates its own physics, wobble, and morphing.

### Step 1: Mouse Tracking
Use `useMotionValue` to store the mouse coordinates. Update them via a global `mousemove` event listener.

### Step 2: The Multi-Segment Chain
Render multiple instances of the Segment component. Pass the *same* mouse motion values to all of them, but give each segment a different `stiffness` and `damping` to create the trail lag.

### Step 3: Directional & Organic Morphing
Inside each segment:
*   Calculate `scaleX` and `scaleY` independently based on `velX` and `velY`.
*   Add an **Organic Wobble**: Use a simple `animate` loop with a phase shift (using `Math.sin`) to make the segments jitter and rotate slightly, mimicking fluid "life".

## 4. Full Code Implementation

Create `CursorFollower.tsx`:

```tsx
"use client";

import React, { useEffect, useState } from "react";
import { motion, useMotionValue, useSpring, useVelocity, useTransform, MotionValue } from "framer-motion";
import { usePathname } from "next/navigation";

export const CursorFollower = () => {
    const pathname = usePathname();
    const [mounted, setMounted] = useState(false);
    
    const mouseX = useMotionValue(0);
    const mouseY = useMotionValue(0);

    useEffect(() => {
        setMounted(true);
        const handleMouseMove = (e: MouseEvent) => {
            mouseX.set(e.clientX);
            mouseY.set(e.clientY);
        };
        window.addEventListener("mousemove", handleMouseMove);
        return () => window.removeEventListener("mousemove", handleMouseMove);
    }, [mouseX, mouseY]);

    // Only render on client and specific paths if needed
    if (!mounted || pathname !== "/profile") return null;

    return (
        <div className="fixed inset-0 pointer-events-none z-[9999] overflow-hidden">
            {/* Lead Segment - High responsiveness */}
            <FollowerSegment mouseX={mouseX} mouseY={mouseY} stiffness={180} damping={28} baseSize={70} baseOpacity={1} zIndex={50} phase={0} />
            {/* Trail Segments - Increasing lag and fading */}
            <FollowerSegment mouseX={mouseX} mouseY={mouseY} stiffness={120} damping={22} baseSize={58} baseOpacity={0.7} zIndex={40} phase={1.5} />
            <FollowerSegment mouseX={mouseX} mouseY={mouseY} stiffness={80} damping={18} baseSize={46} baseOpacity={0.5} zIndex={30} phase={3} />
            <FollowerSegment mouseX={mouseX} mouseY={mouseY} stiffness={50} damping={14} baseSize={35} baseOpacity={0.3} zIndex={20} phase={4.5} />
        </div>
    );
};

const FollowerSegment = ({ mouseX, mouseY, stiffness, damping, baseSize, baseOpacity, zIndex, phase }: any) => {
    // 1. Spring-based position
    const springX = useSpring(mouseX, { stiffness, damping });
    const springY = useSpring(mouseY, { stiffness, damping });

    // 2. Velocity-based transformation logic
    const velX = useVelocity(springX);
    const velY = useVelocity(springY);
    
    // 3. Multi-directional stretching (Independent X/Y)
    const scaleX = useTransform(velX, [-1500, 0, 1500], [1.8, 1, 1.8]);
    const scaleY = useTransform(velY, [-1500, 0, 1500], [1.8, 1, 1.8]);
    
    // 4. Global "Bulge" (Scaling up with total speed)
    const speed = useTransform([velX, velY], ([vx, vy]: any) => Math.sqrt(vx * vx + vy * vy));
    const globalScale = useTransform(speed, [0, 1500], [1, 1.4]);

    // 5. Rotation to face movement
    const rotation = useTransform([velX, velY], ([vx, vy]: any) => {
        if (Math.abs(vx as number) < 1 && Math.abs(vy as number) < 1) return 0;
        return (Math.atan2(vy as number, vx as number) * 180) / Math.PI;
    });

    // 6. Fluid Morphing (Border radius softening)
    const borderRadius = useTransform(speed, [0, 600], ["50%", "38%"]);

    // 7. Visual Smoothing Springs
    const smoothScaleX = useSpring(scaleX, { stiffness: 100, damping: 20 });
    const smoothScaleY = useSpring(scaleY, { stiffness: 100, damping: 20 });
    const smoothGlobalScale = useSpring(globalScale, { stiffness: 100, damping: 20 });
    const smoothRotation = useSpring(rotation, { stiffness: 100, damping: 20 });
    const smoothRadius = useSpring(borderRadius, { stiffness: 100, damping: 20 });

    return (
        <motion.div
            style={{
                x: springX, y: springY,
                scale: smoothGlobalScale, rotate: smoothRotation,
                scaleX: smoothScaleX, scaleY: smoothScaleY,
                translateX: "-50%", translateY: "-50%",
                width: baseSize, height: baseSize,
                opacity: baseOpacity, zIndex
            }}
            className="absolute"
        >
            <motion.div
                animate={{
                    // 8. Organic Wobble / Flutter
                    rotate: [-12 + Math.sin(phase) * 5, 12 + Math.cos(phase) * 5, -12 + Math.sin(phase) * 5],
                    y: [0, -3, 3, 0],
                    x: [0, 2, -2, 0],
                }}
                transition={{ duration: 2.5 + phase, repeat: Infinity, repeatType: "mirror", ease: "easeInOut" }}
                style={{ borderRadius: smoothRadius }}
                className="absolute inset-0 border-2 border-white/20 backdrop-invert bg-white/5 shadow-[0_0_40px_rgba(255,255,255,0.1)]"
            />
        </motion.div>
    );
};
```

## 5. Integration

Add the component to your **Root Layout** (`layout.tsx`) so it sits above all page content and maintains its state during navigation. Ensure it has a high `z-index` (e.g., `9999`) and `pointer-events-none` to avoid blocking interactions.

## 6. Key Refinements for Premium Feel

*   **Tapering**: Always decrease `baseSize` and `opacity` for subsequent segments to create depth.
*   **Shadows**: Use a subtle `white` glow/shadow with low opacity to make the inverter feel like it's emitting light.
*   **Crispness**: Do **not** use `blur` in the `backdrop-filter` if you want readable text; use only `invert(1)` for maximum clarity.
