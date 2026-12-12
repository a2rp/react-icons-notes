# Chapter 29: Animate Icons Responsibly

## Motion should explain a change

A small animation can show loading or expansion, but constant spinning or bouncing can distract users. Animate only when motion communicates a state or transition. Prefer CSS transitions on the SVG or its wrapper instead of rebuilding the component repeatedly.

    .loading-icon {
      animation: spin 1s linear infinite;
    }

    @keyframes spin {
      to { transform: rotate(360deg); }
    }

Respect reduced-motion preferences:

    @media (prefers-reduced-motion: reduce) {
      .loading-icon {
        animation-duration: 0.01ms;
        animation-iteration-count: 1;
      }
    }

A loading message should explain what is happening. If the action can take a long time, provide status text and a way to recover.

## Exercises and answers

1. Why check prefers-reduced-motion?
   Answer: Some users ask the operating system to limit motion.

2. Should a static decorative icon spin continuously?
   Answer: Usually not; animation should have a purpose.

## Challenge and answer

Challenge: Add a short checkmark transition when a save succeeds.

Answer: Trigger the transition only after confirmed success, keep the “Saved” text, make the motion subtle, and provide a reduced-motion rule.

## Key takeaway

Use motion sparingly, connect it to real state, and honor reduced-motion preferences.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React documentation](https://react.dev/learn)
