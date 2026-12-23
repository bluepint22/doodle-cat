# Doodle Cat 🐾

Draw anything. The cat will judge you.

A paint app with a cat critic in the corner. Pick one of 7 cats, each with its own look, face and personality, and it comments on whatever you draw. Click the cat for an art review. **Doodle a cat** makes your chosen cat draw itself in a pose that fits its character.

## The cats
| Cat | Look | Personality |
|---|---|---|
| Tux | Tuxedo, bow tie | Sarcastic |
| Grumbles | Grey tabby | Grumpy |
| Sunny | Ginger | Happy about everything |
| Mochi | Siamese | Only speaks meow (quiet to VERY LOUD) |
| Basho | Black, beret | Speaks only in haiku |
| Duchess | White, crown and monocle | Posh snob |
| Pepper | Calico, headset | Sports commentator |

## Tools
- **Brush (B)**: Pen, Marker, Pencil, Crayon, Spray, Calligraphy, Highlighter, size 1-50
- **Eraser (E)**: its own size (2-120)
- **Fill (F)**, **Line (L)**, **Arrow (A)**, **Rectangle (R)**, **Rounded rectangle (U)**, **Ellipse (O)**, **Triangle (T)**: tick *Filled shapes* for solid shapes, hold Shift for squares, circles and 45° lines
- **Text (X)**: Arial, Calibri, Tahoma, Comic Sans, Papyrus, with bold, italic and size
- **Free select (S)**: draw around something, then drag it or nudge it with the arrow keys. Delete removes it; Ctrl+C, Ctrl+X and Ctrl+V copy, cut and paste; Ctrl+A selects everything
- **Pick (I)**: copies a color from the canvas
- Undo and redo (Ctrl+Z, Ctrl+Y), zoom (Ctrl+scroll or −/+/Fit), canvas size, dark mode, Save PNG
- The dotted circle under the pointer shows the real brush size; the status bar shows size, cursor position and shape dimensions

Phones get a compact layout: **✏️ ▾** opens the tools and **☰ ▾** opens the cat chooser, colors, brush, sizes, fonts, zoom and canvas size. The full toolbar shows on computers, or on a phone when the browser's *Desktop site* option is ticked. The 🖥 / 📱 button switches between the two layouts and remembers your choice. **📲 Install** appears when the browser allows installing the app.

## Files to upload to GitHub
Upload all of these to the top level of the repo:
`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `README.md`

## Host on GitHub Pages
1. Repo **Settings → Pages**: Source **Deploy from a branch**, branch `main`, folder `/ (root)`, then **Save**.
2. Wait 1-3 minutes. The site will be at `https://<username>.github.io/<repo>/`.
3. Optional: click the ⚙️ gear next to **About** on the repo page and tick **Use your GitHub Pages website** so the link shows on the repo.

## Install on your phone
Open the GitHub Pages link in the phone's browser, then:
- **Android (Chrome)**: tap **⋮ → Add to Home screen / Install app**
- **iPhone (Safari)**: tap **Share → Add to Home Screen**

It opens full screen like a normal app and works offline once it has been opened.

**Updating:** after uploading a new `index.html`, change `VERSION` in `sw.js` (e.g. `doodlecat-v2`) so installed phones pick up the new version.
