# Background Slider

![](https://github.com/user-attachments/assets/57092be8-0ebc-4822-bbe5-e559425f261d)

| :placard:  |                                       |
| --------------------- | ------------------------------------- |
| :sparkles: Name       | **Background Slider**                 |
| :label: Technologies  | html, css, javascript                 |
| :rocket: URL          | https://backgroundimgslider.netlify.app|

## About

This project is an interactive background slider built with JavaScript. Users can navigate through fullscreen images using left and right arrows while the page background updates to match the active slide.

## Features

- Fullscreen image slider with smooth transitions
- Left and right navigation arrows
- Infinite loop navigation (next/previous wraps around)
- Active slide highlight with opacity transition
- Synchronized page background with current slide

## How It Works

1. The app selects all slides and arrow buttons from the DOM.
2. A slide index (`activeSlide`) tracks the currently visible image.
3. Clicking the right arrow increments the index and wraps to the first slide at the end.
4. Clicking the left arrow decrements the index and wraps to the last slide at the beginning.
5. On each change, the app updates:
	- The `body` background image
	- The slide with the `active` class