# Chapter 5: Install React Icons

## Add the package to a React project

From the project folder, install React Icons with the same package manager already used by the project:

    npm install react-icons

For other package managers, use the equivalent add command from their current documentation. The installation updates package.json and the lockfile. Keep both in version control so another developer can reproduce the install.

## First import

After installation, import one icon from a documented set:

    import { FaBeer } from "react-icons/fa";

    export function Example() {
      return <p>Time for a drink <FaBeer /></p>;
    }

The exact catalog changes as icon sets are updated. Use the official React Icons documentation’s icon picker or package exports to find current names. If the dev server was already open and cannot resolve the package, restart it after installation.

## Check the install

1. Confirm the command ran in the folder containing package.json.
2. Confirm react-icons appears in package.json.
3. Restart the development server if the import is not found.
4. Check spelling and the set-specific import path.
5. Do not copy node_modules into Git.

## Exercises and answers

1. Which two files normally change after npm install?
   Answer: package.json and the lockfile, such as package-lock.json.

2. Why install inside the app folder?
   Answer: The package manager needs to add the dependency to that project.

## Challenge and answer

Challenge: The app reports “Cannot find module react-icons/fa”. List two checks.

Answer: Confirm the dependency is installed in the correct project and confirm that both the icon name and the set subpath are valid for the installed package version.

## Key takeaway

Install the dependency in the React project, commit the lockfile, and verify the exact import.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React Icons project](https://github.com/react-icons/react-icons); [React documentation](https://react.dev/learn)
