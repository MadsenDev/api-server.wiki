### API Documentation

## Overview

This API server provides two main endpoints: one for generating secure passwords and another for generating harmonious color palettes.

### Base URL
```
https://api.madsens.dev
```

---

## Password Generator API

### Endpoint
```
GET /password
```

### Description
Generates a random password based on the specified criteria.

### Query Parameters
- `length` (integer, optional): The length of the password. Default is 12.
- `includeNumbers` (boolean, optional): Whether to include numbers. Default is `false`.
- `includeSpecialChars` (boolean, optional): Whether to include special characters. Default is `false`.
- `includeUppercase` (boolean, optional): Whether to include uppercase letters. Default is `false`.

### Example Request
```
GET /password?length=16&includeNumbers=true&includeSpecialChars=true&includeUppercase=true
```

### Example Response
```json
{
  "password": "A$1b2C3d4E5f6G7h"
}
```

### Implementation Details
```javascript
const express = require('express');
const router = express.Router();

// Function to generate a random password
const generatePassword = (length, includeNumbers, includeSpecialChars, includeUppercase) => {
  const lowercaseChars = 'abcdefghijklmnopqrstuvwxyz';
  const numbers = '0123456789';
  const specialChars = '!@#$%^&*()_+[]{}|;:,.<>?';
  const uppercaseChars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ';
  let characters = lowercaseChars;

  if (includeNumbers) {
    characters += numbers;
  }
  if (includeSpecialChars) {
    characters += specialChars;
  }
  if (includeUppercase) {
    characters += uppercaseChars;
  }

  let password = '';
  for (let i = 0; i < length; i++) {
    password += characters.charAt(Math.floor(Math.random() * characters.length));
  }
  return password;
};

// Endpoint to generate a password
router.get('/', (req, res) => {
  const length = parseInt(req.query.length) || 12;
  const includeNumbers = req.query.includeNumbers === 'true';
  const includeSpecialChars = req.query.includeSpecialChars === 'true';
  const includeUppercase = req.query.includeUppercase === 'true';
  
  const password = generatePassword(length, includeNumbers, includeSpecialChars, includeUppercase);
  res.json({ password });
});

module.exports = router;
```

---

## Color Palette Generator API

### Endpoint
```
GET /color-palette
```

### Description
Generates a harmonious color palette based on the specified criteria.

### Query Parameters
- `numColors` (integer, optional): The number of colors in the palette. Default is 5.
- `baseColor` (string, optional): The base color in hex format. Default is `#3498db`.
- `scheme` (string, optional): The color scheme to use. Options are `analogous`, `complementary`, `triadic`, `monochromatic`. Default is `complementary`.

### Example Request
```
GET /color-palette?numColors=5&baseColor=%233498db&scheme=analogous
```

### Example Response
```json
{
  "palette": [
    "#3498db",
    "#3498db",
    "#5598db",
    "#3398db",
    "#3498cb"
  ]
}
```

### Implementation Details
```javascript
const express = require('express');
const chroma = require('chroma-js');
const router = express.Router();

// Function to generate analogous colors manually
const generateAnalogousColors = (baseColor, numColors) => {
  const scale = chroma.scale([baseColor, chroma(baseColor).set('hsl.h', '+30'), chroma(baseColor).set('hsl.h', '-30')]);
  return scale.colors(numColors);
};

// Function to generate a harmonious color palette
const generateColorPalette = (baseColor, numColors, scheme) => {
  let palette;
  switch (scheme) {
    case 'analogous':
      palette = generateAnalogousColors(baseColor, numColors);
      break;
    case 'complementary':
      palette = chroma.scale([baseColor, chroma(baseColor).set('hsl.h', '+180')]).mode('lch').colors(numColors);
      break;
    case 'triadic':
      palette = chroma.scale([baseColor, chroma(baseColor).set('hsl.h', '+120'), chroma(baseColor).set('hsl.h', '-120')]).mode('lch').colors(numColors);
      break;
    case 'monochromatic':
      palette = chroma.scale([baseColor].concat(chroma(baseColor).darken(numColors - 1).colors())).mode('lch').colors(numColors);
      break;
    default:
      palette = chroma.scale([baseColor, chroma(baseColor).set('hsl.h', '+180')]).mode('lch').colors(numColors);
  }
  return palette;
};

// Endpoint to generate a color palette
router.get('/', (req, res) => {
  const numColors = parseInt(req.query.numColors) || 5;
  const baseColor = req.query.baseColor || '#3498db'; // Default base color
  const scheme = req.query.scheme || 'complementary'; // Default color scheme
  const palette = generateColorPalette(baseColor, numColors, scheme);
  res.json({ palette });
});

module.exports = router;
```

---

## Server Setup

### Description
Sets up the Express server and defines the routes for the Password Generator and Color Palette Generator APIs.

### Implementation Details
```javascript
const express = require('express');
const app = express();
const port = 3000;

// Routes
const passwordRoutes = require('./routes/passwordRoutes');
const colorPaletteRoutes = require('./routes/colorPaletteRoutes');

// Middleware
app.use('/password', passwordRoutes);
app.use('/color-palette', colorPaletteRoutes);

app.listen(port, () => {
  console.log(`API server is running at http://localhost:${port}`);
});
```

### How to Run
1. Install the required packages:
   ```bash
   npm install express chroma-js
   ```

2. Create the following directory structure:
   ```
   project-directory/
   ├── routes/
   │   ├── passwordRoutes.js
   │   └── colorPaletteRoutes.js
   ├── index.js
   ├── package.json
   ```

3. Add the provided code snippets to the respective files.

4. Start the server:
   ```bash
   node index.js
   ```

5. Access the APIs using the provided endpoints and query parameters.