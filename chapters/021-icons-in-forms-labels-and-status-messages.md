# Chapter 21: Icons in Forms, Labels, and Status Messages

## Keep the form label in text

Icons can reinforce required, valid, or invalid states, but they should not replace a form label or error message. Associate errors with the input using the form’s accessible relationships.

    <label htmlFor="email">Email address</label>
    <input id="email" aria-invalid="true" aria-describedby="email-error" />
    <p id="email-error">
      <FiAlertCircle aria-hidden="true" />
      Enter a valid email address.
    </p>

The visible message communicates the error. The icon is decorative. Do not mark a field invalid before validation has occurred unless the design explains why.

## State changes

When validation results update, make sure the text is available to assistive technology. An icon color alone is not enough. Provide helpful wording and move focus only when appropriate for the form flow.

## Exercises and answers

1. What should an error icon accompany?
   Answer: A clear text error linked to the input.

2. Can a green check alone explain a valid field?
   Answer: No; the state should be understandable without color or shape alone.

## Challenge and answer

Challenge: Add an error for a missing password.

Answer: Keep a visible Password label, set the input’s invalid state when validation runs, connect it to a text error with aria-describedby, and use any alert icon as decorative.

## Key takeaway

Icons reinforce form feedback; labels and messages carry the actual instruction.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [W3C WAI accessible names](https://www.w3.org/WAI/ARIA/apg/practices/names-and-descriptions/); [React docs](https://react.dev/learn)
