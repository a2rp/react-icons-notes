# Chapter 46: Capstone — Create a Responsive Icon-Rich Dashboard

## Project brief

Build a small dashboard with a side navigation, a page heading, summary cards, a recent-activity list, and an action toolbar. Use icons to support recognition without making every item decorative noise.

## Suggested component plan

    Dashboard
      Navigation
      Header
        PageTitle
        ActionToolbar
      SummaryGrid
      ActivityList

Choose one consistent icon family. Create a small icon map for trusted static choices. Use visible text for labels and state. Add responsive CSS so navigation and cards remain usable on a phone.

## Build milestones

1. Set up a React app and install React Icons.
2. Pick icons for navigation, download, and activity states.
3. Build semantic links and buttons with accessible names.
4. Add theme tokens and responsive icon sizes.
5. Test keyboard focus, contrast, and screen-reader names.
6. Add component tests for names, route state, and actions.
7. Inspect the production bundle and verify each upstream icon license.

## Exercises and answers

1. Should the dashboard use a different icon pack for every card?
   Answer: Usually not; a consistent family improves visual coherence.

2. What does a warning icon need besides color?
   Answer: A clear text label or message describing the warning.

## Challenge and answer

Challenge: Add a low-inventory warning card that works at narrow widths and with a screen reader.

Answer: Use a semantic heading and text such as “Only 3 items remain”; add a decorative alert icon; lay out the card with responsive grid/flex; ensure contrast and focus for any action; test keyboard, zoom, and accessible output.

## Key takeaway

A successful icon dashboard is consistent, responsive, accessible, tested, and license-aware.

## References

- [React Icons documentation](https://react-icons.github.io/react-icons/); [React documentation](https://react.dev/learn)
