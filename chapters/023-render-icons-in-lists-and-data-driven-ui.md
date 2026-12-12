# Chapter 23: Render Icons in Lists and Data-Driven UI

## Map data to components

A list can describe each row’s label and icon component. Use a stable key when rendering mapped items so React can track them across updates.

    const items = [
      { id: "home", label: "Home", Icon: FiHome },
      { id: "settings", label: "Settings", Icon: FiSettings }
    ];

    function Menu() {
      return items.map(({ id, label, Icon }) => (
        <a key={id} href={"/" + id}>
          <Icon aria-hidden="true" /> {label}
        </a>
      ));
    }

Here Icon is capitalized because JSX treats uppercase names as components. Use stable IDs, not array indexes, when items can be reordered or removed.

## Keep icon choice trusted

Do not accept arbitrary untrusted strings as module paths and dynamically import whatever the user requests. Map known values to imported components. This keeps the UI predictable and the bundle easier to analyze.

## Exercises and answers

1. Why does React ask for a key in a mapped list?
   Answer: A stable key helps React identify which item changed.

2. Why use a trusted icon map instead of user-provided import paths?
   Answer: It avoids unpredictable module loading and keeps the icon choices controlled.

## Challenge and answer

Challenge: Add a warning row to the menu list.

Answer: Add an item with a stable ID, a label such as “Alerts”, a trusted imported warning icon component, and render the icon as decorative beside the visible label.

## Key takeaway

Use stable data IDs and trusted component references when rendering icon lists.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React Icons project](https://github.com/react-icons/react-icons); [React documentation](https://react.dev/learn)
