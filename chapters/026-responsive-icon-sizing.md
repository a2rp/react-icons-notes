# Chapter 26: Responsive Icon Sizing

## Use context-aware dimensions

An icon should remain legible without overpowering nearby text. For inline symbols, 1em often follows the text size. For controls, use a design token or a responsive CSS rule. Set both width and height to avoid unexpected intrinsic sizing.

    .page-title-icon {
      width: clamp(1.25rem, 2vw, 1.75rem);
      height: clamp(1.25rem, 2vw, 1.75rem);
    }

Use clamp only when gradual scaling helps. A fixed size token may be clearer for buttons and toolbars. Make sure flex containers do not shrink important symbols.

## Test real layouts

Check narrow screens, zoomed text, translated labels, and long content. A responsive icon should not push text out of view or reduce the button’s touch target. Prefer changing the parent layout before shrinking the icon too far.

## Exercises and answers

1. What does clamp provide?
   Answer: A value bounded by a minimum, preferred, and maximum.

2. Why set width and height together?
   Answer: It keeps the SVG’s rendered box predictable.

## Challenge and answer

Challenge: A heading icon is too large on a phone and too small on a wide display.

Answer: Use a bounded responsive size such as clamp with sensible rem minimum and maximum values, then test at narrow widths and with browser zoom.

## Key takeaway

Make icon sizing predictable and verify it in real responsive layouts.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React documentation](https://react.dev/learn)
