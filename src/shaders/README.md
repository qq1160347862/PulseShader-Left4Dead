# Pulse shader sources

Descended from thexa4/source-pbr (branch `feature/pbr-base`), distributed
under the Valve Source SDK licence. The BRDF was since rewritten from scratch
against the OpenPBR Surface spec, so no thexa4 code remains here. The Valve
HLSL headers these include are vendored in `sdk/valve-stdshaders/` - do not
edit those.

Two shader families, each a shared base plus sibling variants.

PBR family:

- `pbr_common_dx9.h` - `CPBRShaderBase`, the shared C++ plumbing, and the
  `BEGIN_PBR_SHADER` macro every PBR variant opens with
- `openpbr_common_ps3_x.h` - the OpenPBR Surface BRDF (base and specular lobes
  only), including the `PBR_BRDF_RAMP` hook a variant wires its own lighting
  curves into
- `pbr_dx9.cpp` + `pulse_pbr_{vs,ps}30.fxc` - `PulsePBR`, plain PBR
- `girlsfrontline_dx9.cpp` + `pulse_girlsfrontline_{vs,ps}30.fxc` -
  `PulseGirlsFrontline`, adding `$face`, `$casthairshadow`, `$stocking`, and the outline

Shared by both families:

- `pulse_fog_ps3_x.h` - Alien Swarm radial fog parameter convention for L4D2,
  replacing the SDK-2013 range calculation; additive flashlight passes fade to black
- `pulse_outline_dx9.h` / `pulse_outline_vs30.h` - inverted-hull outline
- `pulse_shader_convars.h` / `.cpp` - one definition of `mat_fullbright` and
  `mat_specular` for the whole DLL
- `npr_common_dx9.h` / `.cpp` - `CNPRShaderBase`, the shared C++ plumbing, and
  the `BEGIN_NPR_SHADER` macro every NPR variant opens with
- `npr_common_ps3_x.h` - shared NPR HLSL (flashlight, fog, cel step, light attenuation)
- `npr_dx9.cpp` + `pulse_npr_{vs,ps}30.fxc` - `PulseNPR`, the generic cel variant
- `umamusume_dx9.cpp` + `pulse_umamusume_{vs,ps}30.fxc` - `PulseUmamusume`

## Scope

Models only, ps_3_0 only. Both narrowings are deliberate and were applied by
removing code rather than disabling it:

- The lightmapped/brush path is gone, including the `LIGHTMAPPED` combo. Models
  never took it, and a declared-but-skipped combo still consumes static index
  space.
- The shader-model 2b fallback is gone. L4D2 reports dxlevel 100, so it could
  never run.

The NPR shaders follow the same model-only and ps_3_0 scope. They support
opaque, cutout, and translucent character surfaces plus base tint and detail
textures. Eye shaders remain outside its scope.

Every new general surface shader, variant, and rendering pass must preserve
standard VMT rendering controls: `$additive`, `$translucent`, `$alpha`,
`$alphatest` and `$alphatestreference`, `$color`, `$color2`, and `$nodecal`.
Use Source's standard blend modes and honor their depth-write and
destination-alpha implications. A specialized shader may omit transparency
controls when base alpha carries shader data, as PulseToonEye does for its iris.

`PulseNPR` additionally supports `$multiply 1` (default `0`). Its surface and
outline passes multiply the background by the shaded color, with base-texture
alpha and `$alpha` fading the effect to neutral white. `$translucent 1` is
implied; depth and destination-alpha writes are disabled. Fog fades the
multiplication to white, and the flashlight retains its standard additive
lighting pass. `$multiply` and `$additive` are mutually exclusive: specifying
both emits a warning and disables `$multiply`. This parameter is exclusive to
`PulseNPR`.

`PulseNPR` and `PulseUmamusume` support `$outlinehsv "[0 1 1]"`: hue shift in
degrees (wrapping every 360), saturation multiplier, and value multiplier. It
adjusts the linear RGB outline after `$outlinecolor` and `$outlinebaseblend`,
before lighting, material color modulation, and fog. `[0 1 1]` leaves the color
unchanged; `[0 1.5 1]` increases saturation by 50%. Saturation is capped at 1;
negative saturation/value multipliers are treated as zero. Gray stays gray and black
stays black, so use a nonblack `$outlinecolor` to make the adjustment visible.
Future NPR variants should use the same outline HSV control. `PulseGirlsFrontline`
keeps its current outline system without `$outlinehsv`.

## Stencil and the L4D2 survivor glow

L4D2 writes the survivor glow's interior stencil mask while it draws the entity;
the halo is then composited only outside that mask. A material shader that calls
`IShaderDynamicAPI::SetStencilState` during the same draw and then disables
stencil replaces the engine's state for the meshes that follow. Those meshes stop
writing the mask, and the whole model fills solid with the glow colour.

`PulseGirlsFrontline`'s `$face`/`$casthairshadow` hair shadow needs stencil, so it
cannot simply be dropped. The shader saves and restores the engine's state
instead. The first draw patches the shader API's `SetStencilState` slot (170) with
a recorder: materialsystem.dll forwards every engine call through that slot
(`mov eax,[g_pShaderAPI]; mov eax,[eax+0x2A8]; jmp eax`), so each one updates the
saved `ShaderStencilState_t`. Every hair-shadow pass then puts that saved state
back when its `Draw()` returns. Our own state changes bypass the recorder, so the
saved copy is always the engine's, and nothing outside the pass stays changed.

If no engine state has been captured yet - the first frames, or a build where the
shader API object cannot be hooked - the hair-shadow pass draws nothing instead of
falling back to disabling stencil: the glow stays correct and the shadow is
skipped. `-pulse_log` reports `stencil: hook installed`, `stencil: engine state
captured`, and the per-pass `hairshadow:` lines.

The private stencil bit is `0x04`: L4D2's halo stencil test mask is `0xFA`, which
includes `0x40` (the bit the pass used to use) and excludes `0x04`. The bit is
also outside everything the engine writes for the glow mask, so the two never
collide.

This runtime recorder swaps a virtual-table entry, which upstream's
`CONTRIBUTING.md` does not allow ("patches a Valve DLL, hooks the engine"). It is
specific to this fork and must not be proposed upstream as-is. Without the
recorder the pass skips itself, so removing it only costs the hair shadow - the
glow stays correct.

## Face SDF region blending

`PulseGirlsFrontline`'s `$face` path reads one map: R is the authored head-space field, G/B
are the nose lobes, and A is the region mask. The mask is painted as a hard silhouette and
the field is only valid inside it, so wherever the silhouette falls inside the face UVs the
SDF term used to stop on a cut and the skin either side of it met at a visible edge. The
`$facemaptexturetransform` was the only way to move that edge somewhere less obvious, which
is not what a UV alignment control should be spending its range on.

`$facemapedgefeather` (default `48`, in face-map texels; `0` restores the hard edge) turns
the step into a gradient. The C++ converts it to a mip level and the shader reads the mask
from that level of the mip chain: every level is a box average twice as wide as the level
below, so one fetch blurs over that many texels with a filter that is smooth by construction,
instead of a tap kernel that would only add banding. The field is read at the same level near
the silhouette, because its own hard edge there would otherwise leak through the feathered
coverage as a residual step; that blur fades out with the mask, so the authored terminator
keeps its detail in the middle of the face. The nose lobes stay on mip 0, the pair max still
covers both authored halves, and `$facemaptexturetransform` keeps its own meaning: it aligns
the field on the face and no longer has to hide the mask edge.

The feather works on the mask's mip chain, so the face map needs mipmaps (the game's maps
have them). A map with no mips keeps the hard edge.

Values are clamped to `0`-`128` texels, which is mip level 7. `0` - or anything below `1` -
reads mip 0 and reproduces the old hard edge exactly. The unit is a texel of the face map,
not a screen pixel, so the width follows the map rather than the camera: `48` is about 5% of
a 1024-wide map and about 6% of the face region the shipped Phaetusa map covers, while a
2048-wide map needs about twice the value for the same relative softness. A non-power-of-two
value blends the two adjacent levels, which is slightly smoother than a power of two. Values
that large are rarely wanted: past about 96 texels the SDF-shaded area itself starts to
noticeably shrink toward its centre.

## Eyebrow pass-through

`PulseGirlsFrontline`'s `$eyebrow` makes eyebrow and lash meshes read through the
hair in front of them. It is deliberately separate from `$eyelid`: its own
parameters (`$eyebrowalpha`, `$eyebrowzoffset`), its own VS static combo
(`EYEBROW`), and its own snapshot state. `$eyelid`/`$eyelidblend` are not read,
and `$eyelid` keeps its pass-2 overlay.

The mesh is drawn twice:

- **main pass** - the opaque brow at its true depth. Where a hair strand is in
  front, the depth test fails and that part is left to the overlay.
- **pass 2** - the same mesh pulled toward the camera by `$eyebrowzoffset`
  (`|value|`; the sign is ignored) and blended `SRC_ALPHA`/`ONE_MINUS_SRC_ALPHA`
  with `$eyebrowalpha`. It lands on the **hair** where hair covers the brow, so
  that part is semi-transparent. Where nothing covers the brow it lands on the
  main pass's own pixels; 50% of a colour over the same colour is the same
  colour, so the uncovered part stays opaque.

The ordering that makes this work is the material's translucency. The shader
overrides `IsTranslucent()` to report true when `$eyebrow` is set, and the VMT
should also set `$translucent 1`. Source then draws the material with the other
translucent materials, after the model's opaque meshes (including `hairB`/`hairF`
in bodyparts 3/4), so the main pass is depth-tested against the hair and the
overlay can blend over it. Without that ordering the overlay is drawn before the
hair and the effect either disappears or blends over the brow's own main pass.

`$eyebrowalpha` is the overlay alpha and is normally driven by L4N's
`PlayerAttachment` + `RemapValClamp` proxies, which fade it to 0 at the side; the
main-pass brow then remains visible as the normal opaque brow. A static
`$eyebrowalpha` in the VMT is overwritten by those proxies every frame - tune
`range_out_max` instead. `PlayerAttachment` is a client-side material proxy and
cannot be registered by a shader DLL.

A low alpha test (reference 0.004) is enabled on both passes. The main pass uses
the texture's alpha to cut the empty texels of the brow mesh; the overlay uses the
same threshold so a proxy alpha of 0 draws nothing.

Constants: `c14` (VS `SHADER_SPECIFIC_CONST_10`) holds the pull distance for the
overlay; `c36` (PS) holds the pass alpha (1 on the main pass, `$eyebrowalpha` on
the overlay). The ps_3_0 worst combo is rechecked after edits.

## Adding a variant

Variants are siblings, never subclasses of each other. `BEGIN_INHERITED_SHADER`
cannot declare `SHADER_PARAM`s, so an inherited variant would have to put its
params on the shared base, where they would collide with every other variant's.
`BEGIN_NPR_SHADER` / `BEGIN_PBR_SHADER` open a fresh namespace instead, giving
each variant its own params, combos, and constant registers.

`BEGIN_PBR_SHADER` declares the family-wide `$dielectriccoefficient` parameter.
Pass `DIELECTRICCOEFFICIENT` to `PBRSetOpenPBRParams` in every PBR variant.
Its default is `0.04`, preserving the default dielectric reflectance. Values
are clamped to 0..1 and scale IOR-derived F0 by `coefficient / 0.04`, alongside
`$specularweight`. Fully metallic surfaces and `$speculartexture` overrides
are unaffected. Direct lighting, flashlight, and environment lighting share
the resulting F0.

`BEGIN_PBR_SHADER` also declares `$metalnesstransitionbias`. Pass
`METALNESSTRANSITIONBIAS` to `PBRSetOpenPBRParams`, and pass `c33.w` to
`openpbrSetupSurface`. It controls diffuse albedo as
`albedo * pow(1 - metalness, bias)`, leaving specular metalness unchanged.
The default `1` preserves linear diffuse extinction; `2.407` fades diffuse
faster between dielectric and metal. Values below `0.00001` are clamped to
that minimum. `$speculartexture` bypasses this control. The formula was
verified against CSSO's compiled PBR shader and its DLL parameter description.

In every variant's `SHADER_INIT_PARAMS`, use `SET_PARAM_FLOAT_IF_NOT_DEFINED`
to initialize `DIELECTRICCOEFFICIENT` to `0.04f` and `METALNESSTRANSITIONBIAS`
to `1.0f`. Parameter declaration defaults alone are not sufficient initialization.

A new variant is three files and two build lines:

1. `<name>_dx9.cpp` opening with `BEGIN_NPR_SHADER` or `BEGIN_PBR_SHADER`
2. `pulse_<name>_{vs,ps}30.fxc`, seeded by copying the family's base pair
3. `pulse_add_shader_pair(PREFIX pulse_<name> EXTRA_SOURCES <family common>.h)`
   and the `.cpp` added to `add_library` in `CMakeLists.txt`

Do not add a param to a `*_common_dx9.h` to serve one variant - that is the
coupling this layout exists to prevent. Only genuinely engine-facing state that
no variant would change belongs there. The same rule holds in HLSL: a shared
header takes a hook, as `openpbr_common_ps3_x.h` does with `PBR_BRDF_RAMP`, rather
than naming the variant that uses it.

Samplers are fixed family-wide in the common header; the leftover slots are the
variant's, which is where map layouts differ. NPR reserves s0 and s4-s8 and
leaves s1-s3; PBR reserves s0-s7 and s10-s12 and leaves s8-s9.

## Fog and water requirements

Fog and transparent-water compatibility are mandatory for every new shader,
variant, and pass. Preserve the destination-alpha handling established by
commit `9bda496d498362f827b72139b6a1b0f9d309d510`:

- Honor `INT_RENDERPARM_WRITE_DEPTH_TO_DESTALPHA` on eligible opaque passes,
  including outlines. Water-fog alpha takes precedence over depth alpha.
- Keep destination-alpha writes disabled for translucent, alpha-tested,
  flashlight, hair-shadow, and blended overlay passes.
- Use `pulse_fog_ps3_x.h` directly or through `NPRFinalOutput` for L4D2 radial
  fog. Apply fog after lighting; additive flashlight lighting must fade to black.
- Build and test in-game with transparent water, underwater views, and custom
  fog colors/distances/density, with the flashlight on and off. Check outlines
  and overlays where applicable. A successful build alone is insufficient;
  report any unavailable in-game checks as outstanding.

## Static combos

Adding a STATIC axis renumbers the whole static combo space, so the `.inc` and
the C++ must always be regenerated together - they are, since the `.inc` is a
build output.

If a combo makes other axes meaningless, skip them rather than compiling
duplicates. `pulse_girlsfrontline_ps30.fxc` does this for `OUTLINE`: the hull
reads no material feature, so eight axes are skipped under it and the outline
costs 30 compiled combos instead of half the shader. The C++ must then force
those combos off when it selects the outline pass - requesting a skipped combo
resolves to the wrong compiled shader.

## Naming

The shader registers as `PulsePBR` (from the `BEGIN_VS_SHADER` argument) and
the compiled archives are `pulse_pbr_*.vcs` (from the `.fxc` basenames). Those
are independent - renaming one does not require renaming the other - but both
are prefixed so this coexists with other PBR shader mods.

## Combo ranges

Never narrow a combo define's range to avoid compiling variants. The generated
`.inc` still declares the full radix, so a narrowed build makes every static
index resolve to the wrong shader. Skip the combos instead, or remove the
define entirely as `LIGHTMAPPED` was.
