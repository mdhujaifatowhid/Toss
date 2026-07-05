# Toss Picker

A simple single page web app built with plain HTML, CSS, and JavaScript. The interface uses a neumorphic style, meaning soft shadows on a white background give the elements a raised or pressed in look, without using any images or external libraries.

## What it does

The app lets you add a list of items, then randomly picks one of them when you click the Toss button. It can be used for things like deciding what to eat, picking a task to do next, or making any small decision.

## Features

- Two input boxes are shown by default, each with a placeholder text of Add item
- An Add more item button lets you add as many additional input boxes as you want
- A Toss button randomly selects one of the filled in items and displays it below
- Empty input boxes are ignored when picking a random item
- If no items are filled in, the app shows a message asking you to add something first

## Files

- toss-picker.html contains everything needed to run the app. There are no separate CSS or JavaScript files, and no build steps or installations are required.

## How to use it

Open toss-picker.html in any modern web browser. You can open it directly by double clicking the file, no server or internet connection is needed.

1. Type an item into each of the two boxes
2. Click Add more item if you want to add additional items
3. Click Toss to randomly select and display one item

## Code structure

The file is organized into three parts.

Style section
Defines the color variables, the neumorphic shadow effect used on boxes and buttons, and the overall layout that keeps everything centered on the page.

Structure section
Contains the card container, the input list, the Add more item button, the Toss button, and the result display area.

Script section
Handles creating new input boxes, reading the values from all boxes when Toss is clicked, filtering out empty ones, and picking a random item to display.

## Customization

Colors can be changed by editing the variables near the top of the style section, under the root selector. The number of starting input boxes can be changed by adding or removing calls to the createItemBox function near the top of the script section.

## Notes

This project is intended to be simple and beginner friendly. All logic is contained in a single file with comments explaining each step, so it can be read and modified easily even by someone new to web development.
