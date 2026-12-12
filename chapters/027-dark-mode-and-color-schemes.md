# Chapter 27: Dark Mode and Color Schemes

## Prefer theme-aware colors

A dark-mode icon may need a different color for contrast, but it should follow the same theme tokens as text and controls. Use currentColor or semantic variables rather than a hard-coded black or white fill.

    .icon {
      color: var(--text-muted);
    }

    [data-theme="dark"] {
      --text-muted: #c3cad5;
    }

If your app follows the operating system, CSS can respond to prefers-color-scheme. If users can switch themes manually, make the chosen application theme authoritative and update variables consistently.

## Test more than two backgrounds

Check default, hover, focus, disabled, and selected states in both themes. Review contrast against the actual background. A brand icon may have fixed brand colors; do not recolor it in a way that violates brand guidance.

## Exercises and answers

1. What helps an icon adapt when text colors change?
   Answer: currentColor or a semantic CSS variable.

2. Is white always a good dark-mode icon color?
   Answer: No. Contrast and visual hierarchy still matter.

## Challenge and answer

Challenge: A muted icon disappears in dark mode.

Answer: Inspect computed color and background; adjust the dark theme’s muted token; preserve enough contrast; verify hover and focus states; test the whole control with keyboard and high-contrast settings.

## Key takeaway

Treat icons as part of the color system and test every interactive state in every theme.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React documentation](https://react.dev/learn)
