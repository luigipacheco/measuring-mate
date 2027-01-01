# Measuring Mate

A cutting mat on your phone, screen or projector, at real size. Lay a small object on the glass and measure it.

<img src="docs/ink.png" width="260" alt="Ink theme"> <img src="docs/green.png" width="260" alt="Green mat"> <img src="docs/paper.png" width="260" alt="Paper theme">

## Use it

1. Pick your phone. The page suggests it when the browser says which model it is. If yours is missing, type the screen diagonal in inches.
2. Add a ruler, line, circle, box, hexagon, angle or freehand drawing. Each one shows its measurement.
3. Drag the round handle, tap − and +, or type a number until it fits the object.
4. Tap the unit button for mm, cm or inches. Tap the lock before you lay something metal on the screen.

To check the scale, tap the phone name, then **Check with a bank card**.

Themes: Green, Black, White, and the Paper and Ink themes of Animaquina.

## Large screens and projectors

Open the page on the computer that drives the screen and choose **Measure it with a tape**. Go full screen, measure the lime bar on the screen or wall, and type its length. The grid, ruler and new shapes grow in round steps to suit the size. One calibration is kept per browser, so measure again when you move the projector or change screens.

## How it gets to real size

`pixels per mm = screen width in CSS pixels / real screen width in mm`

The real width is the screen's pixel width divided by its published pixels per inch. The mat does not zoom, so it stays 1:1. If the browser's own zoom is not 100%, correct the scale with the bank card check.

## Add a phone

Add a line to `PHONES` in `index.html`: name, pixels across, ppi, and the Android model code if it has one.

## Run it

One HTML file, no build step. Open `index.html`, or serve the folder with `python3 -m http.server`.
