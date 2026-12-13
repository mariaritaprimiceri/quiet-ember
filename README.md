# Quiet Ember

Website for **Quiet Ember**, a fictional handmade candle workshop. Project for the Web Communication exam (University of Milan, December 2026).

**Author:** Maria Rita Primiceri

## View the project

- Website: <https://mariaritaprimiceri.github.io/quiet-ember/>
- Technical presentation: <https://mariaritaprimiceri.github.io/quiet-ember/presentation/presentation.html>

## What it is

A two-page, responsive website that tells the story of a small candle brand and presents eight candles. The "Order" button on each product opens the contact page with the subject of the form already filled in.

## Repository structure

```
quiet-ember/
├── index.html          Home, Our story, The workshop, Candles
├── contacts.html       Contact details and form
├── style.css           Custom styles (CSS variables, animations)
├── script.js           Form validation, cookie banner, pre-filled subject
├── imgs/               Product photos (item1.jpg ... item8.jpg)
├── presentation/
│   ├── presentation.qmd    Quarto source of the slides
│   └── presentation.html   Rendered slides (Reveal.js)
├── LICENSE
└── README.md
```

## Technologies

- HTML5 and CSS3 (custom properties, keyframe animations)
- Bootstrap 5.3.3 (grid, navbar, cards, form validation)
- JavaScript (form validation, cookie banner with `localStorage`)
- Quarto and Reveal.js for the presentation
- GitHub Pages for publishing

## Credits

- [Bootstrap](https://getbootstrap.com/) 5.3.3, loaded from the jsDelivr CDN
- [Font Awesome](https://fontawesome.com/) 6.5.2 (free icons), loaded from cdnjs
- [Google Fonts](https://fonts.google.com/): Young Serif and Hanken Grotesk (site); Playfair Display and Jost (slides)
- [FormSubmit](https://formsubmit.co/) for sending the contact form without a server
- [Quarto](https://quarto.org/) and [Reveal.js](https://revealjs.com/) for the slides
- Product photos: AI-generated images, created with ChatGPT

## Licence

See the `LICENSE` file.
