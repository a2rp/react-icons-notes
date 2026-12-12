# Chapter 45: Build an Accessible Contact Form with Icons

## Goal

Use icons to support form feedback without replacing text labels or instructions.

    import { FiMail, FiAlertCircle } from "react-icons/fi";

    function ContactForm() {
      return (
        <form>
          <label htmlFor="email">Email address</label>
          <div className="field">
            <FiMail aria-hidden="true" />
            <input id="email" name="email" type="email"
              aria-describedby="email-help" />
          </div>
          <p id="email-help">We will reply to this address.</p>
          <button type="submit">Send message</button>
        </form>
      );
    }

When validation finds an error, add a visible message and connect it to the input using aria-describedby. Set aria-invalid only when the field is known to be invalid. Keep icon color decorative; do not use it as the only error signal.

## Exercises and answers

1. Does the envelope icon replace the Email address label?
   Answer: No. The visible label names the input.

2. What does aria-describedby connect?
   Answer: Supplemental help or error text to the form control.

## Challenge and answer

Challenge: Add a missing-email error.

Answer: Render a visible message such as “Enter your email address”, give it a unique ID, connect that ID through aria-describedby, set aria-invalid when validation runs, and optionally add a decorative alert icon.

## Key takeaway

Labels and messages explain the form; icons only reinforce those instructions.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [W3C accessible names](https://www.w3.org/WAI/ARIA/apg/practices/names-and-descriptions/); [React accessibility](https://react.dev/learn)
