# Ex08 Event Registration Web Application
## Date:9.12.26

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
page1

index.html 


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><img class="logo" src="img/logo-1.png" />
<div class="rectangle" ></div>
<div class="text-wrapper" >celenza 2k26</div></div>
</body>
</html>

globals.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}

style.css

.android-compact {
  background-color: #247297;
  width: 100%;
  min-width: 589px;
  min-height: 1105px;
  position: relative;
}

.android-compact .logo {
  position: absolute;
  top: 63px;
  left: 54px;
  width: 483px;
  height: 75px;
  aspect-ratio: 6.65;
  object-fit: cover;
}

.android-compact .rectangle {
  position: absolute;
  top: 199px;
  left: 120px;
  width: 341px;
  height: 62px;
  background-color: #d9d9d9;
}

.android-compact .text-wrapper {
  position: absolute;
  top: 213px;
  left: 166px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 38px;
  letter-spacing: 0;
  line-height: normal;
}

page2

index.html


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><img class="logo" src="img/logo-1.png" />
<div class="rectangle" ></div>
<div class="text-wrapper" >celenza 2k26</div>
<div class="div" ></div>
<div class="text-wrapper-2" >Ref.no:</div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="text-wrapper-3" >Email.id:</div>
<div class="text-wrapper-4" >Mobile.no:</div>
<p class="p" >Free food for sec college</p>
<div class="text-wrapper-5" >students</div></div>
</body>
</html>

globals.css

@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}

style.css

.android-compact {
  background-color: #247297;
  width: 100%;
  min-width: 589px;
  min-height: 1105px;
  position: relative;
}

.android-compact .logo {
  position: absolute;
  top: 63px;
  left: 54px;
  width: 483px;
  height: 75px;
  aspect-ratio: 6.65;
  object-fit: cover;
}

.android-compact .rectangle {
  top: 199px;
  left: 120px;
  width: 341px;
  height: 62px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-compact .text-wrapper {
  position: absolute;
  top: 213px;
  left: 166px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 38px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .div {
  top: 387px;
  left: 61px;
  width: 447px;
  height: 72px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-compact .text-wrapper-2 {
  position: absolute;
  top: 408px;
  left: 88px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 38px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .rectangle-2 {
  top: 517px;
  left: 61px;
  width: 447px;
  height: 72px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-compact .rectangle-3 {
  top: 650px;
  left: 61px;
  width: 447px;
  height: 72px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-compact .text-wrapper-3 {
  position: absolute;
  top: 533px;
  left: 94px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 38px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-4 {
  position: absolute;
  top: 667px;
  left: 99px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 38px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .p {
  position: absolute;
  top: 901px;
  left: 53px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 38px;
  letter-spacing: 0;
  line-height: normal;
}

.android-compact .text-wrapper-5 {
  position: absolute;
  top: 980px;
  left: 206px;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 38px;
  letter-spacing: 0;
  line-height: normal;
}

```

## OUTPUT:
c:\Users\acer\AppData\Local\Packages\MicrosoftWindows.Client.Core_cw5n1h2txyewy\TempState\ScreenClip\{B4A883C2-18DC-47FB-A992-E17A9519D04E}.png

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
