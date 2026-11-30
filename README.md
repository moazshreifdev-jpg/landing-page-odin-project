# Motos — Find Your Next Ride

A static motorcycle landing page built with HTML and CSS as a Foundations project for The Odin Project. The page introduces Motos, presents four motorcycle styles, shares a short brand message, and links visitors back to the bike cards.

## View the page

There is no build step or package installation:

1. Clone the repository:

   ```bash
   git clone https://github.com/moazshreifdev-jpg/landing-page-odin-project.git
   cd landing-page-odin-project
   ```

2. Open `landing-page.html` in a browser, or open the project folder in VS Code and use the Live Server extension.

The page uses Google Fonts to load Roboto. If the font cannot be fetched, it falls back to a system sans-serif font.

## Project structure

```text
.
├── landing-page.html
├── landing-page.css
└── images/
    ├── adventure-motorcycle.jpg
    ├── cruiser-motorcycle.jpg
    ├── moto main.jpg
    ├── motos logojpg.jpg
    ├── sport-motorcycle.jpg
    ├── touring-motorcycle.jpg
    └── work space.jpg
```

- `landing-page.html` contains the page content and section links.
- `landing-page.css` contains the layout, colors, and typography.
- The hero photo and four feature photos are used by the page. `motos logojpg.jpg` and `work space.jpg` are currently in the assets folder but are not referenced in the HTML.

## Page sections

- **Header and hero:** Motos introduction, navigation, and a link to the motorcycle cards.
- **Ride styles:** Sport, cruiser, adventure, and touring motorcycle cards.
- **Brand quote:** A short Motos message on the dark background.
- **Call to action:** A link back to the ride-style cards.
- **Footer:** Project branding and a short tagline.

## Design and technology

- Plain HTML5 and CSS3; no JavaScript, framework, or build tools.
- Roboto font, with a sans-serif fallback.
- Flexbox is used for navigation, hero content, feature cards, quote content, and the CTA.
- Main colors:

  | Use | Color |
  | --- | --- |
  | Header, quote, and footer | `#1F2937` |
  | Buttons, card borders, and CTA | `#C2410C` |
  | Button hover | `#9A3412` |
  | Light text | `#F9FAF8` |
  | Supporting text on dark backgrounds | `#E5E7EB` |
  | Main page background | `#FFFFFF` |

The layout is currently focused on a regular desktop viewport; responsive layouts have not been added yet.

## Photo credits and licenses

The four ride-style photos are from Wikimedia Commons. Their credits and license links are also shown beneath the photos in the page. Keep those attributions if you keep using the images.

| Photo | Creator | License |
| --- | --- | --- |
| [Yamaha YZF-R6](https://commons.wikimedia.org/wiki/File:Yamaha_YZF-R6_bleue.jpg) | A1AA1A | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| [Honda Valkyrie Rune](https://commons.wikimedia.org/wiki/File:Honda_Valkyrie_Rune_01.jpg) | Reg Mckenna | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/) |
| [KTM adventure motorcycle](https://commons.wikimedia.org/wiki/File:KTM_Adventure_motorcycle_with_panniers.jpg) | winkyintheuk | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/) |
| [Motorcycle touring in Patagonia](https://commons.wikimedia.org/wiki/File:Motorcycle_touring_Patagonia.jpg) | Daniel P. Gauer | [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/) |

The hero image is a local project asset at `images/moto main.jpg`. The project does not currently define an overall software license; the image licenses above apply to their respective photos.

## Possible next improvements

These are ideas for future work, not features currently implemented:

1. **Make the layout responsive:** Add breakpoints so the navigation, hero, and four cards work on narrow screens.
2. **Make the CTA useful:** Link it to a real contact page, email address, or signup form instead of the feature cards.
3. **Add a real story section:** The “Our story” navigation link currently points to the quote section.
4. **Improve publishing readiness:** GitHub Pages expects an `index.html` at the site root. Rename `landing-page.html` to `index.html` (and update links/documentation) or publish and visit the explicit `/landing-page.html` path.
5. **Optimize images:** Resize and compress photos for faster loading, and consider modern formats such as WebP.
6. **Polish accessibility:** Check keyboard focus, color contrast, heading order, and navigation behavior.
7. **Clean up unused assets:** Use `motos logojpg.jpg` and `work space.jpg`, or remove them if they are no longer needed.

## Basic Git workflow

From the project directory:

```bash
git status
git add landing-page.html landing-page.css images
git commit -m "Describe your change"
git push
```
