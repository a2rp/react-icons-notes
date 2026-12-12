# Chapter 24: Conditional Icons and State Indicators

## Render the state and explain it

A conditional icon can reflect loading, success, warning, or failure. Keep the state in React data and render the appropriate component. Provide text so users do not need to infer meaning from color alone.

    function SaveStatus({ saved }) {
      return saved
        ? <span><FiCheck aria-hidden="true" /> Saved</span>
        : <span><FiClock aria-hidden="true" /> Saving</span>;
    }

For more complex states, use a clear state model rather than scattered booleans. Avoid showing success before the save request is confirmed.

## Example state model

    idle -> saving -> saved
                 -> error

An error state should include an actionable message. An icon can reinforce it, but not replace text. If the status updates without moving focus, consider whether a polite live region is appropriate for that context; do not announce every decorative change.

## Exercises and answers

1. Should the UI show a success check while the save request is still pending?
   Answer: No; show a pending state until success is confirmed.

2. Is red versus green sufficient to explain success or failure?
   Answer: No. Include visible status text or another clear cue.

## Challenge and answer

Challenge: Show “Upload failed” after a rejected promise.

Answer: Set the React state to error in the catch path, render a warning icon with aria-hidden, and include visible “Upload failed. Try again.” text. Keep the retry action keyboard accessible.

## Key takeaway

Icons can visualize state, but application state and clear text must define its meaning.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React Icons project](https://github.com/react-icons/react-icons); [React documentation](https://react.dev/learn)
