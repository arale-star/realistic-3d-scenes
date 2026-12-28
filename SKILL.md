---
name: "realistic-3d-scenes"
description: "Use when building or upgrading a 3D scene (Three.js, WebGL), such as a game, website or product view, that looks flat, plastic or low-poly and should look realistic or cinematic."
---

# Realistic 3D scenes: 15 techniques

Make a 3D scene look realistic by naming and implementing 15 specific rendering techniques, instead of asking for "better graphics". This applies to any real-time scene: games, website heroes, product views, architecture and environments. Layout, camera and interaction stay the same; only the rendering changes.

The implementation notes are written for Three.js. Other engines have equivalents.

## The 15 techniques

### Surfaces

1. **Photo texture**: use real photographs for surfaces such as asphalt, concrete, wood, fabric, paint and walls. Use tileable, properly licensed textures (CC0 libraries are safest). Set colour textures to sRGB, repeat wrapping, and raise anisotropy so floors and roads stay sharp at a distance.
2. **Normal map**: gives surfaces grain and fine relief without extra geometry. Load as linear data, not sRGB. Tune `normalScale`; too strong looks like crumpled foil.
3. **Roughness map**: wet or polished patches shine, dry or worn areas stay matt. Load as linear data. Vary roughness within one surface; a single uniform value is what makes things look like plastic.
4. **Ambient occlusion**: darkens crevices and the space under objects. Use baked AO maps for static objects, a soft dark contact shadow under anything that rests on the ground, and screen-space AO only if the frame budget allows.
5. **PBR materials**: make paint, glass and metal behave differently under the same light. Use `MeshStandardMaterial` by default: metalness 1 for bare metal and 0 for everything else, with roughness doing the rest. Use `MeshPhysicalMaterial` only where it earns its cost: `clearcoat` for car paint and lacquer, `transmission` for a few hero glass objects. For distant or repeated windows, use a cheap transparent or dark reflective material instead. Metal looks black without an environment map, so set up technique 6 first.

### Light

6. **HDRI sky (environment map)**: light the scene from a real sky or studio photograph. Set it as `scene.environment` so it drives ambient light and reflections, and match the main light's direction and colour to it.
7. **Soft shadow**: shadows with soft edges, such as tree shade on the ground. They also make objects sit on the ground instead of floating. Use one main shadow-casting light with a tight shadow camera around the visible area; make it follow the subject if the subject moves. Tune bias to remove shadow acne and detached shadows.
8. **Translucency**: light glows through leaves, thin fabric or paper. Add a back-lighting term to the material's shader, with alpha-tested cards for foliage. Do not use physical `transmission` for leaves; it is meant for glass and is expensive.
9. **Volumetric light**: visible sunbeams through trees, windows, dust or mist. Start with the cheap version: soft additive beam meshes that fade at the edges and near the camera. Use a screen-space god-ray pass when the sun is in view, and ray-marched volumetric fog only on strong GPUs. Beams must follow the main light's direction and need something in the air to catch them, so pair them with light fog or dust. Keep them faint.

### Reflections and atmosphere

10. **Screen space reflection**: wet or polished surfaces of any shape mirror lights and objects. Restrict it to low-roughness areas, and blend to the HDRI environment where data is missing, because it can only reflect what is on screen.
11. **Planar reflection**: a true mirror image on one flat surface, such as a wet road, still water or a polished floor. It renders the scene again from a mirrored camera, so it also shows things that are off screen. Use it for one flat plane only, at half resolution or lower, and leave small objects out of the mirrored pass. Three.js `Reflector` gives a perfect mirror; for a wet road, blur and fade it by the roughness map so only puddles are sharp. For the same surface choose this or screen space reflection, not both: planar for one flat hero surface, screen space for many or uneven surfaces.
12. **Particles**: smoke, steam, dust, sparks, water spray and flying debris such as brick fragments. Use pooled or instanced sprites with soft fading for smoke and spray, bright short-lived streaks for sparks (they should trigger bloom), and instanced meshes with simple gravity and bounce for solid debris. Tie the emission rate to what causes them, such as speed, heat, impact or contact with water.

### Camera and finish

13. **Bloom**: lamps, screens and signs really glow. Use a high threshold so only bright emissive parts bloom, not the sky or white objects.
14. **Motion blur**: conveys speed. Scale strength with velocity, keep the main subject sharp, and offer an off switch because it makes some people feel sick. Skip it in scenes with little movement.
15. **Color grade**: makes the scene look like film. Apply tone mapping first, then a gentle grade (contrast, warm highlights, cooler shadows) or a LUT. Tone map only once.

## Workflow

1. **Inspect first.** Check the renderer, library version, existing materials and post-processing, and the target device. Rendering APIs change between versions, so check the documentation for the installed one.
2. **Capture a baseline.** Take a screenshot from a fixed camera position and record the frame rate.
3. **Work in this order**, checking the result after each group:
   - HDRI sky and tone mapping (they change how every material looks)
   - PBR materials, photo texture, normal map, roughness map, ambient occlusion
   - Soft shadow, translucency, volumetric light
   - Planar or screen space reflection, particles
   - Bloom, motion blur, color grade
4. **Give each technique a toggle**, so its look and cost can be compared.
5. **Compare with the baseline** from the same camera position. Remove or reduce anything that costs frames without a visible gain.
6. **Report** which techniques are in, which were reduced or skipped and why, and the before and after frame rate.

If a technique does not suit the scene (no foliage, no shiny surfaces, no movement), say so and skip it rather than forcing it in.

## Performance tiers

All 15 at full strength is heavy on phones. Build quality tiers from the start:

- **Low (most phones)**: standard PBR materials without transmission, photo textures, normal and roughness maps, baked AO, small HDRI, contact shadows, light particles, color grade in the material or one cheap pass. No planar or screen space reflection, volumetric light or motion blur; fake reflections with the HDRI and low roughness.
- **Medium**: add real-time soft shadows, translucency, clearcoat paint, beam-mesh sunbeams, half-resolution bloom and, if the scene is light, one low-resolution planar reflection.
- **High (desktop GPU)**: add full-quality planar or screen space reflection, glass transmission on hero objects, god rays or volumetric fog, screen-space AO and motion blur.

Also cap the device pixel ratio (about 1.5 to 2), use compressed textures (KTX2), instance repeated objects, and lower the tier automatically if the frame rate stays low.

## Prompt block to reuse

When the user wants a prompt rather than code, adapt this to their scene and drop what does not apply:

> Keep the layout, camera and interaction unchanged. Upgrade the rendering with: PBR materials so paint, glass and metal each react to light correctly; photo textures on all main surfaces; normal maps for surface grain; roughness maps so wet or polished areas shine and dry areas stay matt; ambient occlusion under objects and in crevices; an HDRI sky that lights the scene; soft shadows; translucent leaves; faint sunbeams through trees or windows; planar reflections on one flat wet or polished surface, or screen space reflections if there are several; particles for smoke, steam, sparks, spray and debris; bloom on light sources only; motion blur that scales with speed; and a filmic color grade. Add low, medium and high quality settings, and show a before and after from the same camera angle.

## Common mistakes

- Loading normal or roughness maps as sRGB, which gives wrong lighting
- Everything equally shiny, or the whole floor a mirror
- Half-metal values on ordinary materials, or metal with no environment map to reflect
- Planar and screen space reflection stacked on the same surface
- Sunbeams so thick they look like solid fog, or that ignore the sun's direction
- Bloom so strong that the image turns hazy
- Main light direction that disagrees with the sky image
- Heavy post-processing used to hide poor textures and lighting
- Claiming an improvement without looking at a rendered screenshot