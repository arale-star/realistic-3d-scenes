---
name: "realistic-3d-scenes"
description: "Use when building or upgrading a 3D scene (Three.js, WebGL), such as a game, website or product view, that looks flat, plastic or low-poly and should look realistic or cinematic."
---

# Realistic 3D scenes: 12 techniques

Make a 3D scene look realistic by naming and implementing 12 specific rendering techniques, instead of asking for "better graphics". This applies to any real-time scene: games, website heroes, product views, architecture and environments. Layout, camera and interaction stay the same; only the rendering changes.

The list of 12 comes from a Threads video by @dhanyindraswara (a motorbike traffic game made with Claude). The implementation notes, order of work and performance advice below are added guidance for Three.js. Other engines have equivalents.

## The 12 techniques

### Surfaces

1. **Photo texture**: use real photographs for surfaces such as asphalt, concrete, wood, fabric, paint and walls. Use tileable, properly licensed textures (CC0 libraries are safest). Set colour textures to sRGB, repeat wrapping, and raise anisotropy so floors and roads stay sharp at a distance.
2. **Normal map**: gives surfaces grain and fine relief without extra geometry. Load as linear data, not sRGB. Tune `normalScale`; too strong looks like crumpled foil.
3. **Roughness map**: wet or polished patches shine, dry or worn areas stay matt. Load as linear data. Vary roughness within one surface; a single uniform value is what makes things look like plastic.
4. **Ambient occlusion**: darkens crevices and the space under objects. Use baked AO maps for static objects, a soft dark contact shadow under anything that rests on the ground, and screen-space AO only if the frame budget allows.

### Light

5. **HDRI sky**: light the scene from a real sky or studio photograph. Set it as `scene.environment` so it drives ambient light and reflections, and match the main light's direction and colour to it.
6. **Soft shadow**: shadows with soft edges, such as tree shade on the ground. Use one main shadow-casting light with a tight shadow camera around the visible area; make it follow the subject if the subject moves. Tune bias to remove shadow acne and detached shadows.
7. **Translucency**: light glows through leaves, thin fabric or paper. Add a back-lighting term to the material's shader, with alpha-tested cards for foliage. Do not use physical `transmission` for leaves; it is meant for glass and is expensive.

### Reflections and atmosphere

8. **Screen space reflection**: wet or polished floors mirror lights and objects. Restrict it to low-roughness areas, and blend to the HDRI environment where data is missing, because it can only reflect what is on screen.
9. **Particles**: smoke, steam, dust and water spray. Use pooled or instanced sprites with soft fading, and tie the emission rate to what causes them, such as speed, heat or contact with water.

### Camera and finish

10. **Bloom**: lamps, screens and signs really glow. Use a high threshold so only bright emissive parts bloom, not the sky or white objects.
11. **Motion blur**: conveys speed. Scale strength with velocity, keep the main subject sharp, and offer an off switch because it makes some people feel sick. Skip it in scenes with little movement.
12. **Color grade**: makes the scene look like film. Apply tone mapping first, then a gentle grade (contrast, warm highlights, cooler shadows) or a LUT. Tone map only once.

## Workflow

1. **Inspect first.** Check the renderer, library version, existing materials and post-processing, and the target device. Rendering APIs change between versions, so check the documentation for the installed one.
2. **Capture a baseline.** Take a screenshot from a fixed camera position and record the frame rate.
3. **Work in this order**, checking the result after each group:
   - HDRI sky and tone mapping (they change how every material looks)
   - Photo texture, normal map, roughness map, ambient occlusion
   - Soft shadow, translucency
   - Screen space reflection, particles
   - Bloom, motion blur, color grade
4. **Give each technique a toggle**, so its look and cost can be compared.
5. **Compare with the baseline** from the same camera position. Remove or reduce anything that costs frames without a visible gain.
6. **Report** which techniques are in, which were reduced or skipped and why, and the before and after frame rate.

If a technique does not suit the scene (no foliage, no shiny surfaces, no movement), say so and skip it rather than forcing it in.

## Performance tiers

All 12 at full strength is heavy on phones. Build quality tiers from the start:

- **Low (most phones)**: photo textures, normal and roughness maps, baked AO, small HDRI, contact shadows, light particles, color grade in the material or one cheap pass. No screen space reflection or motion blur; fake reflections with the HDRI and low roughness.
- **Medium**: add real-time soft shadows, translucency and half-resolution bloom.
- **High (desktop GPU)**: add screen space reflection, screen-space AO and motion blur.

Also cap the device pixel ratio (about 1.5 to 2), use compressed textures (KTX2), instance repeated objects, and lower the tier automatically if the frame rate stays low.

## Prompt block to reuse

When the user wants a prompt rather than code, adapt this to their scene and drop what does not apply:

> Keep the layout, camera and interaction unchanged. Upgrade the rendering with: photo textures on all main surfaces; normal maps for surface grain; roughness maps so wet or polished areas shine and dry areas stay matt; ambient occlusion under objects and in crevices; an HDRI sky that lights the scene; soft shadows; translucent leaves; screen space reflections on wet or polished ground; particles for smoke, steam and spray; bloom on light sources only; motion blur that scales with speed; and a filmic color grade. Add low, medium and high quality settings, and show a before and after from the same camera angle.

## Common mistakes

- Loading normal or roughness maps as sRGB, which gives wrong lighting
- Everything equally shiny, or the whole floor a mirror
- Bloom so strong that the image turns hazy
- Main light direction that disagrees with the sky image
- Heavy post-processing used to hide poor textures and lighting
- Claiming an improvement without looking at a rendered screenshot