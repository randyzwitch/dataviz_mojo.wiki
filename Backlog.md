# dataviz_mojo backlog

What's deliberately *not* built yet, and why. This package started as
a deliberately small first vertical slice, not a scaled-down version
of the eventual API -- built specifically so real rendered output
could inform the remaining grammar decisions instead of guessing at
them up front; entries below are what that approach has left open so
far. For what's already built and the reasoning behind it, see
[Changelog](Changelog).

## Explicitly still open (deferred until real usage informs them, not forgotten)

- **`Mark.BAR`/`Mark.GROUPED_BAR`/`Mark.STACKED_BAR`/`Mark.ARC` layering**
  — `render_layers` (see the Changelog's own "Done" section) is
  scoped to `Mark.POINT`/`LINE`/
  `AREA`; layering bars (plain, grouped, or stacked) or arcs (concentric
  donuts sharing one center) is real, separate work --
  each mark's own domain shape (bands, angular sweep) needs its own
  answer for what "shared" even means, not a small extension of the
  continuous-domain concatenation `render_layers` does today.
- **Per-*series* name/legend within `render_layers`** — a caller
  distinguishing several layers by flat color alone (each layer's own
  `Theme.mark_color`, not per-point encoding within one layer -- see
  "render_layers per-point encoding and legends," in the
  Changelog, for that already-supported case) still has no "which layer is which"
  legend to label them with -- `Plot` has no per-series name/label
  field yet for one to be built from, a real, separate feature from
  per-point encoding.
- **Rotated/diagonal x-axis tick labels for long category names** —
  unlike the dynamic *left* margin (y-axis labels, drawn to the left of
  their own tick, so a wider label directly needs a wider margin --
  see the Changelog's own "Done" section for both that and the
  now-also-dynamic legend column), growing `Theme.margin_bottom` itself wouldn't actually fix
  long x-axis category names: those labels are drawn horizontally,
  single-line, *centered under* their own tick, so a wider label needs
  more *horizontal* room (risking overlap with its neighbors), not more
  vertical space below the axis -- more bottom margin doesn't touch
  that problem at all. The real fix is rotating long x-tick labels
  (diagonal, the common convention other charting libraries reach for
  here) when they'd otherwise overlap -- genuinely new work, not a
  small extension of the dynamic-margin mechanism: `_TextRequest`
  already supports `rotation` (added for `Plot.labels()`'s own y-axis
  title), but deciding *when* labels are wide enough to need it, and
  how the freed-up bottom margin then gets sized for a diagonal label's
  own vertical extent instead of a horizontal one's, is real, separate
  design work.
