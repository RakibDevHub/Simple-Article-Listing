<!-- Please update value in the {}  -->

<h1 align="center">Simple Article Listing | devChallenges</h1>

<div align="center">
   Solution for a challenge <a href="https://devchallenges.io/challenge/simple-article-listing" target="_blank">Simple Article Listing</a> from <a href="http://devchallenges.io" target="_blank">devChallenges.io</a>.
</div>

<div align="center">
  <h3>
    <a href="#">
      Demo
    </a>
    <span> | </span>
    <a href="#">
      Solution
    </a>
    <span> | </span>
    <a href="https://devchallenges.io/challenge/simple-article-listing">
      Challenge
    </a>
  </h3>
</div>

<!-- TABLE OF CONTENTS -->

## Table of Contents

- [Overview](#overview)
    - [What I learned](#what-i-learned)
    - [Useful resources](#useful-resources)
- [Built with](#built-with)
- [Features](#features)
- [Contact](#contact)
- [Acknowledgements](#acknowledgements)

<!-- OVERVIEW -->

## Overview

![screenshot](https://user-images.githubusercontent.com/16707738/92399059-5716eb00-f132-11ea-8b14-bcacdc8ec97b.png)

This project is a submission for the **Simple Article Listing** challenge on devChallenges.io. The goal was to build a clean, responsive article listing component that displays technology-related posts with an image, title, and publication date.

In this solution, I built a static webpage that showcases three articles using semantic HTML and modern CSS (Flexbox). The layout adapts well to different screen sizes, maintaining readability and visual harmony. The design follows the provided mockup with a centered title, a decorative separator, and a vertical list of articles – each featuring a rounded image on the left and text content on the right.

**What have I learned/improved?**

- Reinforced my understanding of CSS Flexbox for creating flexible, aligned layouts.
- Practiced using Google Fonts (Poppins) to match modern typography trends.
- Improved attention to detail when matching design specifications (spacing, image sizes, border-radius).
- Learned to structure a component-based HTML/CSS file without external libraries.

**My wisdom:** Start with mobile-first design, but in this case, I used a flexible container that gracefully shrinks on smaller screens. Consistent spacing (`gap`, `padding`) makes the UI feel balanced.

### What I learned

While building this simple article listing, I deepened my practical knowledge in the following areas:

- **Flexbox alignment**: Using `display: flex`, `gap`, and `align-items: center` to perfectly align images and text content.
- **CSS custom properties (variables)**: Though not heavily used here, I set up color variables like `#4D5562` for dates to keep consistency.
- **Responsive images**: Ensuring all article images have a fixed `width` and `height` with `object-fit: cover` to maintain aspect ratio.
- **Typography hierarchy**: Applied distinct font weights and sizes for the title (600 / 20px) and date (500 / 14px) for better scannability.
- **Component reusability**: The `.article` class can be easily extended to add more entries.

```css
.article {
  display: flex;
  gap: 60px;
  max-width: 775px;
  align-items: center;
}

.article img {
  width: 170px;
  height: 170px;
  object-fit: cover;
  border-radius: 12px;
}
```

## Useful resources

- **MDN Web Docs** - Flexbox - Helped me revisit flexbox properties like gap and align-items.
- **Google Fonts** - Poppins - The clean, modern font used throughout the project.
- **devChallenges.io** - The platform that provided the challenge and design inspiration.

## Built with

- Semantic HTML5 markup

- CSS custom properties (variables)

- Flexbox

- CSS Grid (minimal, for the main container structure)

- Google Fonts (Poppins)

No JavaScript frameworks or libraries were used – just pure HTML and CSS.

## Features

- **Responsive article listing** – The layout adapts to different viewport widths.

- **Visually appealing cards** – Each article includes a decorative image, a bold title, and a formatted publication date.

- **Consistent spacing** – Uniform gaps between elements and sections for a polished look.

- **Custom typography** – "Poppins" font family provides a modern and clean appearance.

- **Decorative separator** – An SVG element adds visual interest between the title and the article list.

This application/site was created as a submission to a DevChallenges challenge. The project fully implements the required "Simple Article Listing" UI.

## Acknowledgements

**devChallenges.io** for providing the design and the opportunity to practice frontend skills.

**MDN** for their excellent CSS documentation.

## Author

- Protfolio [Md Rakibul Islam](https://portfolio-pi-seven-54.vercel.app/)
- GitHub [@RakibDevHub](https://{github.com/rakibdevhub})

Coded by Md Rakibul Islam | Challenge by devChallenges.io
