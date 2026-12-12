# Chapter 44: Build a Reusable Dashboard Action Toolbar

## Goal

Create a toolbar that accepts action definitions and renders accessible icon buttons. Keep the button behavior in the component and pass trusted icon components as data.

    import { FiDownload, FiRefreshCw, FiMoreHorizontal } from "react-icons/fi";

    const actions = [
      { id: "download", label: "Download report", Icon: FiDownload },
      { id: "refresh", label: "Refresh data", Icon: FiRefreshCw },
      { id: "more", label: "More options", Icon: FiMoreHorizontal }
    ];

    function Toolbar({ onAction }) {
      return (
        <div role="toolbar" aria-label="Report actions">
          {actions.map(({ id, label, Icon }) => (
            <button key={id} type="button" aria-label={label}
              onClick={() => onAction(id)}>
              <Icon aria-hidden="true" />
            </button>
          ))}
        </div>
      );
    }

A complete ARIA toolbar may need arrow-key behavior depending on the interaction pattern. If you do not implement that pattern, a labeled group of buttons may be more appropriate than role=toolbar.

## Exercises and answers

1. Why should each button have a specific name?
   Answer: Screen-reader users need to distinguish the actions.

2. Should action IDs come from arbitrary user input?
   Answer: No. Use a trusted list of supported actions.

## Challenge and answer

Challenge: Disable Download while a report is being generated.

Answer: Pass a disabled state to the button, preserve its accessible name, provide a visible loading/status message, and ensure other actions remain usable as intended.

## Key takeaway

Build reusable controls around semantic actions and implement any ARIA interaction pattern completely.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [W3C accessible names](https://www.w3.org/WAI/ARIA/apg/practices/names-and-descriptions/); [React accessibility](https://react.dev/learn)
