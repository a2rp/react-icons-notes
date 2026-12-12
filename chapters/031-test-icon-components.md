# Chapter 31: Test Icon Components

## Test what users rely on

A test should check meaningful behavior: the button has a name, the link points to the right place, or a status message appears. Avoid asserting fragile SVG path data unless the path itself is the requirement.

    render(<button aria-label="Close"><FiX aria-hidden="true" /></button>);
    expect(screen.getByRole("button", { name: "Close" })).toBeInTheDocument();

This is a Testing Library-style example. Install and configure the test tools used by your project, and follow their current syntax.

## Useful test layers

- Unit test a reusable icon wrapper’s props and classes.
- Component test an icon button’s accessible name and click behavior.
- Visual test the icon in its real theme and layout.
- Build test confirms the icon import resolves in production tooling.

If a component has state, test the visible status and user action rather than React implementation details.

## Exercises and answers

1. What is a better test target: exact SVG path text or the button’s accessible name?
   Answer: Usually the accessible name, because it reflects user-facing behavior.

2. Should a decorative icon have a role that changes the expected button name?
   Answer: No; mark it decorative so the button name comes from its label.

## Challenge and answer

Challenge: Test a delete icon button.

Answer: Render the component, query the button by its accessible name such as “Delete item”, click it, and assert the expected delete confirmation or callback. Do not depend on the icon’s internal path.

## Key takeaway

Test accessible behavior and application outcomes, not incidental SVG markup.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React documentation](https://react.dev/learn)
