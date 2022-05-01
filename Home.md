# Welcome to the PyPalEx Wiki!
# Purpose
The purpose of PyPalEx is to be a bare-bones tool with the sole task of **ONLY** extracting colors from images. Nothing more. Nothing less.  
The extracted color palettes are organized in a way that resembles a color-scheme in the json file, but this organization of extracted colors is only meant for the ease of use by artist and those in the tech community that decide to use this tool to make their own theme managers. It's up to the people that use this tool to decide how they want to use the data in the json file(s).

# Under The Hood
This page is just going to explain how the palette extractor works.

## Definitions
6 Base Color: *[red, yellow, green, cyan, blue, magenta]*  
3 Palettes Extracted: *[light, normal, dark]*

## Process of Extraction
1. First, all the base colors are extracted from the image and placed into a dictionary:
   - { 'Red': [2D list of red colors], 'Yellow': [2D list of yellow colors], 'Green': [2D list of green colors],  
       'Cyan': [2D list of cyan colors], 'Blue': [2D list of blue colors], 'Magenta': [2D list of magenta colors] }
2. Then PyPalEx checks for any missing colors: if some of the base colors are missing from the image where the colors were extracted from, PyPalEx will borrow colors from the colors already present in the image and use that as the replacement for the missing color(s).
3. Each of these 6 base colors is then organized by their lightness/brightness value in the image:
   - { 'Red': ([2D list of light red colors], [2D list of normal red colors], [2D list of dark red colors]),  
       'Yellow': ([2D list of light yellow colors], [2D list of normal yellow colors], [2D list of dark yellow colors]),  
       'Green': ([2D list of light green colors], [2D list of normal green colors], [2D list of dark green colors]),  
       'Cyan': ([2D list of light cyan colors], [2D list of normal cyan colors], [2D list of dark cyan colors]),  
       'Blue': ([2D list of light blue colors], [2D list of normal blue colors], [2D list of dark blue colors]),  
       'Magenta': ([2D list of light magenta colors], [2D list of normal magenta colors], [2D list of dark magenta colors]) }
4. Only **ONE** color, for each of the light/normal/dark palettes, is selected from each of the 6 base colors.
   - **_NOTE_**: There is a tiny bit of randomness in the selection process as well. Example: There are 1,000 light red colors in the image. 5 of those light red colors appear exactly 20 times each while the rest of the light red colors may appear less than 15 times each. If that is the case, then PyPalEx will randomly choose one of these 5 light red colors that appear the most and use that for the light red color.
   - { 'Red': [light red, normal red, dark red], 'Yellow': [light yellow, normal yellow, dark yellow],  
       'Green': [light green, normal green, dark green], 'Cyan': [light cyan, normal cyan, dark cyan],  
       'Blue': [light blue, normal blue, dark blue], 'Magenta': [light magenta, normal magenta, dark magenta] }
5. The **MOST** dominant color in the image, that appears the most, is selected to be used as the black and white color.
6. The **MOST** and **LEAST** dominant color in the image is selected to be the background and the foreground.
   - The background is always a shade of the most dominant color.
   - The foreground is always a shade of the least dominant color.
7. The background and foreground saturation and lightness values are hardcoded, to avoid clashing colors.

## Organization of Color Palettes into Color-Scheme Resemblance
1. **The Light color scheme:**
   - foreground: "light foreground" (hardcoded to be dark)
   - background: "light background" (hardcoded to be light)
   - normal colors: "normal palette"
   - bright colors: "dark palette"
2. **The Normal color scheme:**
   - foreground: "normal foreground" (hardcoded to be between light and dark, with some saturation)
   - background: "normal background" (hardcoded to be between light and dark)
   - normal colors: "dark palette"
   - bright colors: "light palette"
3. **The Dark color scheme:**
   - foreground: "dark foreground" (hardcoded to be light)
   - background: "dark background" (hardcoded to be dark)
   - normal colors: "normal palette"
   - bright colors: "light palette"