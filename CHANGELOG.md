
# Change Log

This file gives a high level overview of the changes introduced between versions, relative to version 1.0.

## [1.2] - Unreleased

### Look changing enhancements
- #277: This will ensure defined and portable behavior across renderers.
- #256: This PR adds a safety clamp to the result of metallic F82-tint model Fresnel calculations, preventing any negative reflectance values and therefore improving physical correctness and rendering quality for metallic surfaces.
- #247: This alters the behavior of `specular_weight` when applied to the dielectric base, so that the refraction direction is *not* modified by `specular_weight`,
as this control is designed to vary only the reflectivity without disturbing the refraction appearance. Thus the reflection highlight and the refraction direction are
effectively decoupled, in an unphysical but artistically convenient way.
- #240: Fixes a bug in the MaterialX graph, where the edge-tint color for the generalized_schlick_bsdf was multiplied by `specular_weight`, but the whole lobe was multiplied by `specular_weight` as well.
- #251: Fixes a bug in the MaterialX implementation of thin-walled subsurface, where `specular_color` was accounted for in both the BSDF weights and as an explicit multiplier.
- #250: This PR ensures that the `geometry_thin_walled` property, which indicates if a material's geometry should be treated as "thin-walled" (i.e., like a sheet or membrane without interior volume), is correctly connected to and represented within the <surface> node of MaterialX.
- #231: Introduces a new parameter called `emission_weight`, providing a simple $[0,1]$ dimensionless scale facto r for the `emission_luminance`.
- #238: Prior to this change, if `specular_weight` was set to a value greater than 1, it could lead to unphysical metallic Fresnel factors > 1. By introducing the clamp, the code ensures that, regardless of the value given to specular_weight, the resulting metal Fresnel reflectance remains within a physical range.
- #314: Refines the clamp of #238. Rather than clamping the scaled metallic Fresnel curve, a `specular_weight` greater than 1 now boosts the F0 and F82 colors (i.e. `base_weight` * `base_color` and `specular_color`), each clamped to $[0,1]$, while a `specular_weight` of at most 1 still scales the whole metallic lobe (so the look is unchanged in that range). The result is always a valid F82-tint Fresnel curve bounded in $[0,1]$, and unlike the previous clamp it can be expressed in the MaterialX graph via the parameters of `generalized_schlick_bsdf`.
- #320: The metal is now a physical conductor. Its complex IOR, per color channel, is the unique one whose Fresnel factor passes through `base_weight` * `base_color` at normal incidence and through `specular_color` times the Schlick reflectance at 82° (the same two colors as the previous F82-tint model, which it closely matches at `specular_weight` 1). `specular_weight` modulates this complex IOR in the same way as it already modulates the IOR of the dielectric base, at any value. Below 1, the metal keeps a physical Fresnel rim as it fades out, rather than the whole lobe being scaled. Above 1, its reflectance at normal incidence rises to `specular_weight` times `base_weight` * `base_color`, capped at 1, which replaces the boost of both metal colors from #314. Edge tints darker than any conductor can produce (below the range of real metals) are applied by an extra residual edge tint, which dims the conductor around 82° only, so the metal keeps the full `specular_color` range of the F82-tint model. A thin film on the metal sits on this conductor, with any residual edge tint applied afterwards, so a vanishingly thin film has no effect, and as `specular_weight` goes to zero the film remains as a free-standing film, as on the dielectric base. The reference MaterialX graph uses `conductor_bsdf`, with the complex IOR computed in the graph with the closed-form approximation that the spec recommends. It applies the residual edge tint at the facing ratio, since `conductor_bsdf` has no per-microfacet input for it.

### Additive enhancements

### Bug fixes
- #317: Fixes a bug in the MaterialX graph (introduced in #253) where the base under the coat was connected to a non-existent `coat_color` node, which MaterialX silently replaced with white, so `coat_color` did not tint the coated base.

## [1.1] - Jun 28, 2024

 - #211: This won't make much difference to the look in implementations that ignore the adjacent IORs of the film, but for those that take it into account, this will make the film visible rather than invisible by default (since `specular_ior` is 1.5 by default, and `coat_ior` 1.6).

 - #217: This change enables Zeltner sheen in the reference implementation of OpenPBR, leveraging the new functionality in MaterialX.

## [1.0] - Jun 4, 2024

 - _First release._


