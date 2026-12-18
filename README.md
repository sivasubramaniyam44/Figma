# Ex09 Event Registration Web Application
## Date: 10-12-26

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:

```

image 1 
index.html

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Sports Day Event</title>
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<main class="android-compact" aria-label="Sports Day Event">
<img
      class="sport"
      src="img/sport-1.png"
      alt=""
      aria-hidden="true"
    >
<img
      class="image"
      src="img/image-2.png"
      alt=""
      aria-hidden="true"
    >
<img
      class="text-on-path"
      src="img/text-on-path.svg"
      alt=""
      aria-hidden="true"
    >
<img
      class="img"
      src="img/image.svg"
      alt="Savetha Engineering College Sports Day event emblem"
    >
<img
      class="SPORTS-DAY-EVENT"
      src="img/SPORTS-DAY-EVENT.svg"
      alt=""
      aria-hidden="true"
    >
<button
      class="button-open-links"
      type="button"
      aria-label="Log in"
    >
<img
        src="img/button-open-links-navigate-design-2.svg"
        alt=""
        aria-hidden="true"
      >
</button>
<button
      class="button-open-links-2"
      type="button"
      aria-label="Enter password"
    >
<img
        src="img/button-open-links-navigate-design.svg"
        alt=""
        aria-hidden="true"
      >
</button>
</main>
</body>
</html>

global.css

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

style.css

.android-compact {
  background-color: #ffffff;
  width: 100%;
  min-width: 412px;
  min-height: 917px;
  position: relative;
}

.android-compact .sport {
  position: absolute;
  top: 0;
  left: 0;
  width: 412px;
  height: 917px;
  aspect-ratio: 0.55;
  object-fit: cover;
}

.android-compact .image {
  position: absolute;
  top: 326px;
  left: 88px;
  width: 223px;
  height: 215px;
  aspect-ratio: 1.04;
  object-fit: cover;
}

.android-compact .text-on-path {
  position: absolute;
  top: 218px;
  left: 93px;
  width: 214px;
  height: 215px;
}

.android-compact .img {
  position: absolute;
  top: 227px;
  left: 99px;
  width: 208px;
  height: 198px;
}

.android-compact .SPORTS-DAY-EVENT {
  position: absolute;
  top: 318px;
  left: 108px;
  width: 178px;
  height: 56px;
}

.android-compact .button-open-links {
  position: absolute;
  width: 127px;
  height: 59px;
  top: 617px;
  left: 142px;
}

.android-compact .button-open-links-2 {
  position: absolute;
  width: 170px;
  height: 59px;
  top: 705px;
  left: 111px;
}
.android-compact {
  position: relative;
  width: 100%;
  min-width: 412px;
  min-height: 917px;
  overflow: hidden;
  background-color: #ffffff;
}

.android-compact .sport {
  position: absolute;
  top: 0;
  left: 0;
  width: 412px;
  height: 917px;
  aspect-ratio: 0.55;
  object-fit: cover;
}

.android-compact .image {
  position: absolute;
  top: 326px;
  left: 88px;
  width: 223px;
  height: 215px;
  aspect-ratio: 1.04;
  object-fit: cover;
}

.android-compact .text-on-path {
  position: absolute;
  top: 218px;
  left: 93px;
  width: 214px;
  height: 215px;
}

.android-compact .img {
  position: absolute;
  top: 227px;
  left: 99px;
  width: 208px;
  height: 198px;
}

.android-compact .SPORTS-DAY-EVENT {
  position: absolute;
  top: 318px;
  left: 108px;
  width: 178px;
  height: 56px;
}

.android-compact .button-open-links,
.android-compact .button-open-links-2 {
  display: block;
  padding: 0;
  border: 0;
  background: transparent;
  font: inherit;
  cursor: pointer;
}

.android-compact .button-open-links:focus-visible,
.android-compact .button-open-links-2:focus-visible {
  outline: 3px solid #1d4ed8;
  outline-offset: 4px;
  border-radius: 14px;
}

.android-compact .button-open-links {
  position: absolute;
  top: 617px;
  left: 142px;
  width: 127px;
  height: 59px;
}

.android-compact .button-open-links-2 {
  position: absolute;
  top: 705px;
  left: 111px;
  width: 170px;
  height: 59px;
}

.android-compact .button-open-links img,
.android-compact .button-open-links-2 img {
  display: block;
  width: 100%;
  height: 100%;
}

image 2 
index.html

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Sports Selection</title>
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<main class="android-compact" aria-label="Sports selection">
<header>
<img
        class="image"
        src="img/image-1.png"
        alt="Saveetha Engineering College Autonomous, affiliated to Anna University, TNEA Code 1216"
      >
</header>
<img
      class="img"
      src="img/image-2.png"
      alt=""
      aria-hidden="true"
    >
<nav aria-label="Select a sport">
<button
        class="button-open-links"
        type="button"
        aria-label="Select Kabbadi"
      >
<img src="img/image.svg" alt="" aria-hidden="true">
</button>
<button
        class="button-open-links-2"
        type="button"
        aria-label="Select Cricket"
      >
<img src="img/button-open-links-navigate-design.svg" alt="" aria-hidden="true">
</button>
<button
        class="button-open-links-3"
        type="button"
        aria-label="Select Football"
      >
<img src="img/button-open-links-navigate-design-2.svg" alt="" aria-hidden="true">
</button>
</nav>
</main>
</body>
</html>

global.css 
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

style.css
.android-compact {
  background-color: #ffffff;
  width: 100%;
  min-width: 412px;
  min-height: 917px;
  position: relative;
}

.android-compact .image {
  top: 12px;
  left: 10px;
  width: 391px;
  height: 79px;
  aspect-ratio: 4.97;
  position: absolute;
  object-fit: cover;
}

.android-compact .img {
  top: 0;
  left: 0;
  width: 412px;
  height: 917px;
  aspect-ratio: 1.5;
  position: absolute;
  object-fit: cover;
}

.android-compact .button-open-links {
  position: absolute;
  width: 206px;
  height: 89px;
  top: 326px;
  left: 103px;
}

.android-compact .button-open-links-2 {
  width: 190px;
  top: 452px;
  position: absolute;
  height: 89px;
  left: 111px;
}

.android-compact .button-open-links-3 {
  width: 203px;
  top: 578px;
  position: absolute;
  height: 89px;
  left: 111px;
}
.android-compact {
  position: relative;
  width: 100%;
  min-width: 412px;
  min-height: 917px;
  overflow: hidden;
  background-color: #ffffff;
}

.android-compact .image {
  position: absolute;
  top: 12px;
  left: 10px;
  z-index: 2;
  display: block;
  width: 391px;
  height: 79px;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.android-compact .img {
  position: absolute;
  top: 0;
  left: 0;
  z-index: 1;
  display: block;
  width: 412px;
  height: 917px;
  aspect-ratio: 1.5;
  object-fit: cover;
}

.android-compact nav {
  position: relative;
  z-index: 3;
}

.android-compact .button-open-links,
.android-compact .button-open-links-2,
.android-compact .button-open-links-3 {
  display: block;
  padding: 0;
  border: 0;
  background: transparent;
  cursor: pointer;
  appearance: none;
}

.android-compact .button-open-links {
  position: absolute;
  top: 326px;
  left: 103px;
  width: 206px;
  height: 89px;
}

.android-compact .button-open-links-2 {
  position: absolute;
  top: 452px;
  left: 111px;
  width: 190px;
  height: 89px;
}

.android-compact .button-open-links-3 {
  position: absolute;
  top: 578px;
  left: 111px;
  width: 203px;
  height: 89px;
}

.android-compact .button-open-links > img,
.android-compact .button-open-links-2 > img,
.android-compact .button-open-links-3 > img {
  display: block;
  width: 100%;
  height: 100%;
}

.android-compact .button-open-links:focus-visible,
.android-compact .button-open-links-2:focus-visible,
.android-compact .button-open-links-3:focus-visible {
  outline: 3px solid #1a73e8;
  outline-offset: 3px;
}

image 3 
index.html 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Saveetha Engineering College</title>
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<main class="android-compact">
<img
      class="image"
      src="img/image-1.png"
      alt="Saveetha Engineering College, Autonomous, affiliated to Anna University"
      width="391"
      height="79"
    >
</main>
</body>
</html>

global.css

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

style.css
.android-compact {
  background-color: #ffffff;
  width: 100%;
  min-width: 412px;
  min-height: 917px;
  display: flex;
}

.android-compact .image {
  margin-top: 26px;
  width: 391px;
  height: 79px;
  margin-left: 10px;
  aspect-ratio: 4.97;
  object-fit: cover;
}
.android-compact {
  background-color: #ffffff;
  display: flex;
  min-height: 917px;
  min-width: 412px;
  width: 100%;
}

.android-compact .image {
  aspect-ratio: 4.97;
  height: 79px;
  margin-left: 10px;
  margin-top: 26px;
  object-fit: cover;
  width: 391px;
}
```
## OUTPUT:
img 1
![alt text](<WhatsApp Image 2026-12-18 at 12.51.41 PM.jpeg>)
img 2
![alt text](<WhatsApp Image 2026-12-18 at 12.51.41 PM (1).jpeg>)
img 3
![alt text](<WhatsApp Image 2026-12-18 at 12.51.41 PM (2).jpeg>)

## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
