# Chapter 13: Set Size, Color, and Basic Visual Styles

## Start with the surrounding text

Icons are often most consistent when their size follows nearby text and their color follows the parent. The size prop offers a quick fixed size; CSS can make sizing responsive or match typography.

    <button className="save">
      <FiHeart size="1em" aria-hidden="true" />
      Save
    </button>

    .save {
      color: #2457a6;
      font-size: 1rem;
    }

    .save svg {
      width: 1em;
      height: 1em;
    }

An em-based icon follows the current font size. Use design tokens for colors rather than scattering arbitrary hex values. Check that icons remain visible in disabled, hover, dark, and high-contrast states.

## Examples

A small inline icon may be 1em next to body text. A toolbar icon may use a consistent 20px token. A status icon should not rely on color alone; add a text label or accessible name.

## Exercises and answers

1. What does 1em sizing help with?
   Answer: It lets the icon scale with the surrounding text size.

2. Why is color alone a weak status cue?
   Answer: Some users cannot distinguish the color, and the meaning may be unclear.

## Challenge and answer

Challenge: Make a check icon align with a 16px label and inherit the label color.

Answer: Set the parent’s font size, use 1em for width/height or the size prop, and use currentColor or inherited color. Add “Saved” text beside it.

## Key takeaway

Choose size and color consistently, and never rely on appearance alone to communicate meaning.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React Icons project](https://github.com/react-icons/react-icons); [React documentation](https://react.dev/learn)
