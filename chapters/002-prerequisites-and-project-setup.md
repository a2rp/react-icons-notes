# Chapter 2: Prerequisites and Project Setup

## What to know first

You will be most comfortable if you can read basic JavaScript, JSX, and React components. JSX is the syntax that lets a component describe UI:

    function Welcome() {
      return <h1>Hello</h1>;
    }

An icon is used inside that JSX just like another component. If you have not built a React app yet, create one using the current official instructions for your chosen tool. React and build tools change, so avoid old setup commands copied from outdated tutorials.

## Prepare a small practice project

Use a folder that has a package.json and a working development script. Start the app before installing icons so you know the baseline works. Keep your notes and experiments in a separate branch or commit if this is an existing project.

A simple project layout might be:

    src/
      App.jsx
      main.jsx
      styles.css
    package.json

Do not add dependency setup to a static HTML file; React Icons components need a React build environment.

## Example: confirm the environment

    npm --version
    node --version

Then use the project’s existing package manager consistently. If it uses npm, do not mix in yarn or pnpm lockfiles without a reason.

## Exercises and answers

1. What file usually describes project dependencies?
   Answer: package.json.

2. Why keep the same package manager as the project?
   Answer: Different package managers can produce competing lockfiles and inconsistent installs.

## Challenge and answer

Challenge: Make a component that renders a heading and a short paragraph before installing React Icons.

Answer:

    export function App() {
      return <main><h1>Icon practice</h1><p>Ready to add an icon.</p></main>;
    }

## Key takeaway

Start from a working React project and understand its package manager before adding the icon dependency.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React Icons project](https://github.com/react-icons/react-icons); [React documentation](https://react.dev/learn)
