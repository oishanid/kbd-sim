# ⌨️ KBD Sim

This is a little 75% mechanical keyboard you can type on in your browser. Made with plain HTML, CSS, and JavaScript, no frameworks.

![KBD Sim demo](docs/KBDSimDemo.gif)

**Try it live:** https://oishanid.github.io/kbd-sim/

## 🌟 Highlights

- Full 75% layout: function row, number row, arrows, and the Del/End/PgUp/PgDn column
- Every key you press on your real keyboard presses on screen, using `keydown` and `keyup`
- Smooth press and spring back animation using CSS transform
- Dark colorway with blue accent keys (Esc, Enter, Space, arrows)

**Coming next:** I'm adding a Web Audio API sound engine (overlapping keystrokes, different sounds for different keys, slight pitch changes). The current version is animation only.

## 💭 Why I made this

I like mechanical keyboards, and I wanted to learn JavaScript by building something I would actually want to use for fun. KBD Sim is just a keyboard that feels good to press (without things like a score, text box, or timer). It's also my first real JavaScript project, so I learned the language while building it.

## 🎮 How to use it

All you have to do is open the page and type. You need a physical keyboard and a modern browser (Chrome, Firefox, Safari, or Edge). Clicking or tapping the on screen keys does nothing.

## 💻 Run it locally

This project uses JavaScript modules, and since browsers block those when you open `index.html` by double clicking it, you need to run it from a local server.

**Option A: VS Code (easiest)**
1. Download or clone the project/repo.
2. Install [Visual Studio Code](https://code.visualstudio.com/) if you don't have it already.
3. In VS Code, go to Extensions and install **Live Server**.
4. Open the project folder in VS Code.
5. Right click `index.html` and choose **Open with Live Server**.
6. Your browser will open the page locally and you can start typing!

**Option B: Python**
1. Install [Python](https://www.python.org/downloads/) if you don't have it.
2. Open a terminal in the project folder.
3. Run `python -m http.server`
4. Visit `http://localhost:8000` (or whatever it gives you) in your browser.

## 🗂️ Project structure

```
kbd-sim/
├── index.html      page skeleton with an empty #keyboard container
├── style.css       colors, grid layout, keycap look, pressed state
├── js/
│   ├── main.js     starts everything
│   ├── layout.js   the 75% keyboard layout, written as data
│   ├── build.js    turns that data into HTML elements
│   └── input.js    listens for key presses and releases
```

**The layout is data.** In `layout.js`, each key is a small object, and the board is an array of rows:
 
```js
key("Enter", "ENTER", 9, true)   // code, label, width, is it a blue accent key?
```
 
- `code` is the name the browser uses for the physical key (like `KeyQ` or `Enter`)
- `label` is the text printed on the keycap
- `span` is how wide the key is
- the last value marks the blue keys
 
**The grid.** Each row is a CSS grid with 64 columns (16 key widths, 4 columns each). A normal key spans 4 columns, Shift spans 9, and Space spans 25. Every row adds up to exactly 64, which is what keeps the edges lined up.
 
**Building the board.** `build.js` loops over the layout and creates two nested elements per key. The outer one holds its spot in the grid and never moves. The inner one, the keycap, is what you see and what animates. That way pressing a key doesn't push surrounding keys around.
 
**Pressing keys.** `input.js` adds a `pressed` class to the matching keycap on `keydown` and removes it on `keyup`.
 
**Colors.** The key colors are CSS variables, so the whole board can be recolored by changing a few lines.

## 🐛 Bugs I ran into
 
- **The first row was shorter than the others.** The function row's spacing added up to more than 64 columns, so the last item wrapped onto a second line and squashed the whole row. Fixing the math fixed the row.
- **My `pressed` class went on the wrong element.** The `data-code` lives on the outer key, not the keycap, so my CSS never matched. I had to search inside it for the keycap.

## 📚 What I learned
 
- How event listeners work, and what `event.code` is
- Building HTML from data with loops instead of typing 80 keys by hand
- Splitting a project into modules with `import` and `export`
- CSS grid, custom properties, pseudo-elements, and transitions

## 🙏 Credits and how I used help
 
- I learned JavaScript basics from [Bro Code's JavaScript Full Course](https://www.youtube.com/watch?v=lfmg-EJ8gm4) on YouTube.
- The layout and colors are inspired by a 75% keyboard I used as a visual reference.

## 📄 License

MIT. See [LICENSE](LICENSE).