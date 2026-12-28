# realistic-3d-scenes

A Claude skill that makes flat, plastic-looking 3D scenes (Three.js, WebGL) look realistic. It works for games, websites, product views and environments.

Instead of asking for "better graphics", it applies 12 named rendering techniques:

| Group | Techniques |
|---|---|
| Surfaces | Photo texture, normal map, roughness map, ambient occlusion |
| Light | HDRI sky, soft shadow, translucency |
| Reflections and atmosphere | Screen space reflection, particles |
| Camera and finish | Bloom, motion blur, color grade |

It also covers the order to apply them, low/medium/high quality settings for phones and desktops, common mistakes, and a prompt you can reuse.

## Install

**Claude Code:**

```bash
git clone https://github.com/arale-star/realistic-3d-scenes ~/.claude/skills/realistic-3d-scenes
```

**Claude app:** download `SKILL.md` and add it as a custom skill.

## Use

Ask Claude something like:

> Make this Three.js scene look realistic. Keep the layout and camera the same.

## Credit

The list of 12 techniques comes from a [Threads video by @dhanyindraswara](https://www.threads.com/@dhanyindraswara/post/DhdMgSCgZ03). The implementation notes, workflow and performance advice were added for this skill.

## License

[MIT](LICENSE)
