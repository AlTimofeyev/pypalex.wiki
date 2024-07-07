<h2 align=center>PURPOSE</h2>
<p align="justify">
The purpose of PyPalEx is to be a bare-bones tool with the sole task of <b>ONLY</b> extracting colors from images. Nothing more. Nothing less. The extracted color palettes are organized in a way that resembles a color-scheme in the json file, but this organization of extracted colors is only meant for the ease of use by artists and those in the tech community that decide to use this tool to make their own theme managers. It's up to the people that use this tool to decide how they want to use the data in the json file(s). PyPalEx is currently a Command Line tool but should also be importable into Python projects via the <code>import</code> keyword.
</p>

<h2 align=center>TABLE OF CONTENTS</h2>

- [**Archive of Palette Examples**](https://github.com/AlTimofeyev/pypalex/wiki/Archive-of-Palette-Examples)
- [**Configuration File**](https://github.com/AlTimofeyev/pypalex/wiki/Configuration-File)
- [**Under The Hood**](#under-the-hood)
  - [**Definitions**](#definitions)
  - [**Process of Extraction**](#process-of-extraction)
  - [**Organization of Color Palettes into Color-Scheme Resemblance**](#organization-of-color-palettes-into-color-scheme-resemblance)
- [**Using Pastel Options**](#using-pastel-options)
  - [**`--pastel` Option**](#--pastel-option)
  - [**`--pastel-light` Option**](#--pastel-light-option)
  - [**`--pastel-normal` Option**](#--pastel-normal-option)
  - [**`--pastel-dark` Option**](#--pastel-dark-option)

<h2 align=center id="under-the-hood">UNDER THE HOOD</h2>

This section is just going to explain how the palette extractor works.

### Definitions
- Base Colors: There are 6 base colors that are extracted from every image.
  - *[red, yellow, green, cyan, blue, magenta]*  
- Color Types: Each base color has 3 color types.
  - *[light, normal, dark]*
- Palettes: There are 3 color palettes, where each palette is a combination of the 6 base colors that are of a single color type.
  - light palette: *[light red, light yellow, light green, light cyan, light blue, light magenta]*  
  - normal palette: *[normal red, normal yellow, normal green, normal cyan, normal blue, normal magenta]* 
  - dark palette: *[dark red, dark yellow, dark green, dark cyan, dark blue, dark magenta]* 
- Color Schemes: There are 2 color schemes that are organized using the 3 color palettes.
  - light color scheme: *[normal palette, dark palette]*
  - dark color scheme: *[normal palette, light palette]*

### Process of Extraction
1. First, all the base colors are extracted from the image and placed into a dictionary:
   - { 'Red': [2D list of red colors], 'Yellow': [2D list of yellow colors], 'Green': [2D list of green colors],  
       'Cyan': [2D list of cyan colors], 'Blue': [2D list of blue colors], 'Magenta': [2D list of magenta colors] }
2. Each of these 6 base colors is organized by their brightness values into three color types (light, normal, dark):
   - { 'Red': ([2D list of light red colors], [2D list of normal red colors], [2D list of dark red colors]),  
       'Yellow': ([2D list of light yellow colors], [2D list of normal yellow colors], [2D list of dark yellow colors]),  
       'Green': ([2D list of light green colors], [2D list of normal green colors], [2D list of dark green colors]),  
       'Cyan': ([2D list of light cyan colors], [2D list of normal cyan colors], [2D list of dark cyan colors]),  
       'Blue': ([2D list of light blue colors], [2D list of normal blue colors], [2D list of dark blue colors]),  
       'Magenta': ([2D list of light magenta colors], [2D list of normal magenta colors], [2D list of dark magenta colors]) }
3. Only **ONE** color from each of the light/normal/dark color types is selected for each of the 6 base colors.
   - { 'Red': [light red, normal red, dark red], 'Yellow': [light yellow, normal yellow, dark yellow],  
       'Green': [light green, normal green, dark green], 'Cyan': [light cyan, normal cyan, dark cyan],  
       'Blue': [light blue, normal blue, dark blue], 'Magenta': [light magenta, normal magenta, dark magenta] }
   - A variation of Euclidean Distance is used to select each of these colors.
   - There is a tiny bit of variation that was purposefully left in during this selection process, but the variation is so minor that it is barely noticeable and can be removed in the future if requested by the users.
4. PyPalEx then checks for any missing colors and borrows them from one of the already-extracted colors.
   - During this color borrowing process, the hue of the borrowed color is shifted slightly so that you don't have two of the same exact color.
5. The hue of the **MOST** dominant color in the image, that appears the most, is selected to be used as the black and white color.
6. The hue of the **MOST** dominant color in the image and it's complimentary hue is selected to be the background and the foreground.
   - The background is always a shade of the most dominant color.
   - The foreground is always a shade of the complementary color.
7. The background and foreground saturation and lightness values are hardcoded, to avoid clashing colors and for better contrast.

### Organization of Color Palettes into Color-Scheme Resemblance
1. **The Light color scheme:**
   - background: "light background" (hardcoded to be light)
   - foreground: "dark foreground" (hardcoded to be dark)
   - normal colors: "normal palette"
   - bright colors: "dark palette"
2. **The Dark color scheme:**
   - background: "dark background" (hardcoded to be dark)
   - foreground: "light foreground" (hardcoded to be light)
   - normal colors: "normal palette"
   - bright colors: "light palette"

<h2 align=center id="using-pastel-options">USING PASTEL OPTIONS</h2>
<p align="justify">
As mentioned in the README description, PyPalEx also has pastel options for the user to use that affect the color palettes. To avoid misunderstandings, color palette in this case will only refer to the 6 base colors and not the black, white, background or foreground colors. Below you will find some examples of how the pastel options affect the color palettes in the organized color-schemes.
</p>

### `--pastel` Option
1. **The Light color scheme:**
   - background: "light background" (hardcoded to be light)
   - foreground: "dark foreground" (hardcoded to be dark)
   - normal colors: "normal **_pastel_** palette"
   - bright colors: "dark **_pastel_** palette"
2. **The Dark color scheme:**
   - background: "dark background" (hardcoded to be dark)
   - foreground: "light foreground" (hardcoded to be light)
   - normal colors: "normal **_pastel_** palette"
   - bright colors: "light **_pastel_** palette"

### `--pastel-light` Option
1. **The Light color scheme:**
   - background: "light background" (hardcoded to be light)
   - foreground: "dark foreground" (hardcoded to be dark)
   - normal colors: "normal palette"
   - bright colors: "dark palette"
2. **The Dark color scheme:**
   - background: "dark background" (hardcoded to be dark)
   - foreground: "light foreground" (hardcoded to be light)
   - normal colors: "normal palette"
   - bright colors: "light **_pastel_** palette"

### `--pastel-normal` Option
1. **The Light color scheme:**
   - background: "light background" (hardcoded to be light)
   - foreground: "dark foreground" (hardcoded to be dark)
   - normal colors: "normal **_pastel_** palette"
   - bright colors: "dark palette"
2. **The Dark color scheme:**
   - background: "dark background" (hardcoded to be dark)
   - foreground: "light foreground" (hardcoded to be light)
   - normal colors: "normal **_pastel_** palette"
   - bright colors: "light palette"

### `--pastel-dark` Option
1. **The Light color scheme:**
   - background: "light background" (hardcoded to be light)
   - foreground: "dark foreground" (hardcoded to be dark)
   - normal colors: "normal palette"
   - bright colors: "dark **_pastel_** palette"
2. **The Dark color scheme:**
   - background: "dark background" (hardcoded to be dark)
   - foreground: "light foreground" (hardcoded to be light)
   - normal colors: "normal palette"
   - bright colors: "light palette"