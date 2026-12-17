# Gift Card Maker

Create a colourful gift card in seconds, celebrate with confetti, and download it as a PNG. This small project also includes a private, browser-based File Converter for images and text files.

**Live demo:** [Gift Card Maker](https://abusufian777.github.io/gift-card-maker/) - [File Converter](https://abusufian777.github.io/gift-card-maker/converter.html)

> Screenshot placeholder: a preview of the Birthday theme card beside the design panel, showing the live gradient card, theme buttons, and Download PNG button. A real screenshot can be added here later as `screenshot.png`.

## Features

### Gift Card Maker (`index.html`)

- 5 colourful themes: Birthday, Thank You, Congrats, Friendship, and New Year
- Receiver name, sender name, and a custom message with a character counter
- Live preview with gradient design and decorative CSS shapes - no images needed
- Random message button with kind, ready-made messages for every theme
- Confetti animation button
- Download the finished card as a 1200 x 750 PNG, drawn by hand with the Canvas API
- Copy message button for sharing the text anywhere
- Fully responsive, so it works nicely on phones and desktops

### File Converter (`converter.html`)

- Image converter: PNG, JPG, and WebP conversion using canvas
- Quality slider for JPG and WebP, plus optional resize width
- Image preview with file name, dimensions, and size before you convert
- Text file tools: convert between TXT, Markdown, JSON, and CSV
- CSV to JSON, JSON to CSV, and CSV to a Markdown table
- JSON pretty-print and minify buttons
- 100% client-side: files are never uploaded to a server

## How to Use

### Online with GitHub Pages

1. Open the [Gift Card Maker](https://abusufian777.github.io/gift-card-maker/).
2. Choose a theme, add the names and your message.
3. Press **Confetti** for fun, then **Download PNG** to save your card.
4. Need to convert a file instead? Open the [File Converter](https://abusufian777.github.io/gift-card-maker/converter.html), choose a file, pick the output format, and download.

### Locally on your computer

1. Download or clone this repository.
2. Open `index.html` in any modern browser - that is it, no build step and no installation.
3. Open `converter.html` the same way, or use the navigation links at the top of each page.

## Tech Used

- HTML5 for structure
- CSS3 for gradients, decorative shapes, and the responsive layout
- Vanilla JavaScript for the live preview, confetti, and file conversion
- Canvas API for drawing the downloadable card and converting images
- File API and Blob URLs for reading and downloading files locally

No frameworks, no libraries, and no build tools.

## Project Structure

- `index.html` - the Gift Card Maker page
- `converter.html` - the File Converter page
- `README.md` - this file
- `LICENSE` - the MIT licence

## Contributing

Ideas and improvements are welcome. Feel free to open an issue or send a pull request, especially for new card themes or extra converter formats.

## Licence

This project is open source under the [MIT Licence](LICENSE).

---

If you like this project, please give it a star - it really helps and makes my day. Thank you!
