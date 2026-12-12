# Chapter 30: Use React Icons with TypeScript

## Type icon components explicitly

TypeScript can help when a component receives another icon component as a prop. React Icons exposes shared types in its package; confirm the export against the installed version.

    import type { IconType } from "react-icons";

    type ActionProps = {
      Icon: IconType;
      label: string;
    };

    function Action({ Icon, label }: ActionProps) {
      return (
        <button type="button">
          <Icon aria-hidden="true" />
          {label}
        </button>
      );
    }

The button’s visible label names the control, so the icon is decorative. A wrapper may also accept size or className, but type only the props your component actually uses.

## Troubleshoot type errors

Check the package version, imported type name, React type versions, and whether your wrapper expects a component or an already-created element. Component type and element type are different: IconType describes a component; JSX.Element is a rendered result.

## Exercises and answers

1. What does IconType represent?
   Answer: A component that can render an icon, not a rendered icon element.

2. When do you need a type for an icon prop?
   Answer: When passing the component itself into another component.

## Challenge and answer

Challenge: Add an optional class name to Action.

Answer: Extend ActionProps with className?: string, pass it to the button or icon according to the design, and avoid forwarding arbitrary unknown props without defining them.

## Key takeaway

Use the icon component type for component props and confirm exported types in your installed version.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React Icons repository](https://github.com/react-icons/react-icons); [React TypeScript guide](https://react.dev/learn/typescript)
