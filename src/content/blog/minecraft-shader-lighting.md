---
title: "Writing a Minecraft Shader: Lighting Basics"
description: "Implementing basic Phong lighting in a Minecraft shader pack – from understanding the rendering pipeline to seeing results."
pubDate: 2026-03-15
tags: ["graphics", "shaders", "minecraft", "opengl"]
draft: false
---

## Why Minecraft Shaders?

Minecraft's shader packs are a great way to learn graphics programming:
- Immediate visual feedback
- Simple geometry (everything is blocks!)
- Active community with tons of resources

## The Rendering Pipeline

Minecraft shaders work by intercepting the rendering pipeline:

```
Game Logic → Vertex Shader → Geometry → Fragment Shader → Screen
```

## Basic Phong Lighting

Here's a simplified fragment shader implementing Phong lighting:

```glsl
#version 330 core

in vec3 fragPos;
in vec3 normal;
in vec2 texCoord;

uniform vec3 lightPos;
uniform vec3 viewPos;
uniform sampler2D diffuseTexture;

out vec4 fragColor;

void main() {
    // Ambient
    float ambientStrength = 0.1;
    vec3 ambient = ambientStrength * vec3(1.0);
    
    // Diffuse
    vec3 norm = normalize(normal);
    vec3 lightDir = normalize(lightPos - fragPos);
    float diff = max(dot(norm, lightDir), 0.0);
    vec3 diffuse = diff * vec3(1.0);
    
    // Specular
    float specularStrength = 0.5;
    vec3 viewDir = normalize(viewPos - fragPos);
    vec3 reflectDir = reflect(-lightDir, norm);
    float spec = pow(max(dot(viewDir, reflectDir), 0.0), 32);
    vec3 specular = specularStrength * spec * vec3(1.0);
    
    vec3 result = (ambient + diffuse + specular) * texture(diffuseTexture, texCoord).rgb;
    fragColor = vec4(result, 1.0);
}
```

## Challenges

1. **Minecraft's coordinate system** – Y is up, not Z
2. **Block faces** – Only visible faces are rendered
3. **Performance** – Must run on integrated graphics

## Results

The difference is dramatic – from flat shaded blocks to proper lighting with shadows and highlights.

## Next Steps

- Add shadow mapping
- Implement water reflections
- Screen-space ambient occlusion (SSAO)

---

*Shader code available on GitHub (when I clean it up).*
