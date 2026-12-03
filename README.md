# Todo
Basic Todo list project using react

## Features

- Add an item with the + button or the Enter key (blank items are ignored)
- Edit an item in place (the input switches to edit mode)
- Delete one item, or clear the whole list with the "CHECKLIST" button
- The list is saved to `localStorage`, so it survives a page reload

## Run it

The repository holds the source files only. To run them, drop them into a new React app:

```bash
npx create-react-app todo && cd todo
npm install @fortawesome/react-fontawesome @fortawesome/free-solid-svg-icons @fortawesome/fontawesome-svg-core
```

Copy `App.js` and `index.js` into `src/`, and `Todo.js` and `style.css` into `src/components/`
(`App.js` imports `./components/Todo`). Then run `npm start`.
