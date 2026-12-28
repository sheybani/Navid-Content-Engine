# NAVID Website Design Language — Product Adaptation

This is a selective translation of the NAVID website's visual language into a productivity interface. It is not a request to reproduce the homepage or import unrelated project identities.

## Visual primitives to reuse

- Restrained star/nebula field as low-contrast background atmosphere.
- Fine orbital paths and geometric line-work as section framing.
- Deep navy with cyan/blue accents and restrained highlights.
- Glass-like surfaces for navigation and selected summary panels.
- Small reveal transitions for meaningful sections.
- Carefully bounded pointer lighting on fine-pointer devices.

## Product-specific adaptation

The five NAVID stages become a workflow navigator, not five decorative marketing cards. The research, writing and evidence areas stay visually calm, solid and readable. Avoid glass or motion behind dense text, forms, data tables or long drafts.

## Motion contracts

- Prefer transform and opacity.
- Reuse shared scheduling; no independent animation loop per card.
- Pause decorative movement when offscreen or document-hidden.
- Support reduced motion and keyboard use.
- Do not intercept native scrolling or touch gestures.
- Keep effects progressive: the interface remains complete with motion disabled.

## Performance and asset rules

- No new animation framework for small effects.
- No remote fonts or hotlinked artwork.
- Avoid full-screen blur, heavy filters, unnecessary canvas work or expensive per-frame geometry.
- Do not copy website source wholesale; reuse design principles and approved reusable patterns.

## Review checklist

- Does the visual help orientation, hierarchy or feedback?
- Is content still clear with reduced motion?
- Is focus visible and contrast sufficient?
- Does narrow mobile remain usable?
- Is the effect worth its rendering and maintenance cost?
