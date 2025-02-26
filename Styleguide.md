# Styleguide

This styleguide defines the default styles, colors, fonts, and sizes used in the design system. This allows developers to quickly add on to the design system, or utilize a complementary design system with parent projects that utilize Komponent.

## Colors

The color scheme is defined in the `:root` pseudo-class in the `index.css` file. The default color scheme is as follows:

```cs
:root {

    /* Default Color Schemes */
    --primary-color: #2a2a2a;
    --secondary-color: #f1f1f1;
    --primary-text-color: #ffffff;
    --secondary-text-color: #000000;
    --primary-hover-color: #1a1a1a;
    --secondary-hover-color: #dfdfdf;

    }
```

## Fonts

The default Font is [Inter](https://rsms.me/inter/), a sans-serif font that is easy to read and looks great on all devices. The font is imported in the `index.css` file:

```css
@font-face {
    font-family: 'Inter';
    src: url('./assets/fonts/Inter-VariableFont_slnt\,wght.ttf') format('truetype');
    font-weight: normal;
    font-style: normal;
}
```