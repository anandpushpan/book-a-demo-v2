Drop customer logos here as JPG.

Required filenames (all lowercase, ASCII, hyphenated):

  ministry-foreign-affairs.jpg
  elkjop.jpg
  tekna.jpg
  gjensidige.jpg
  strawberry.jpg
  kongsberg.jpg
  ehin.jpg
  circle-k.jpg

Until a file exists at /logos/<slug>.jpg, the LogoStrip component
gracefully renders a labeled placeholder tile in its place — no code
changes required to swap them in.

Sizing: anything ≥ 200px tall is fine. Logos render at ~40px height
in greyscale by default, full colour on hover.

NOTE on JPG: JPGs cannot have a transparent background, so each logo
will sit on its own white rectangle inside the (white) page section.
That's usually fine for a strip on a white background, but if you have
SVG or transparent PNG versions later they'll look noticeably cleaner.
