# Ex09 Event Registration Web Application
## Date:3/12/2026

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

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="registration" ><div class="event-details" ><div class="event-category" ><div class="category" >A COMMUNITY EVENT</div></div>
<div class="event-title" >Good ideas start<br/>with people.</div>
<p class="introduction" >Join us for an inspiring evening of fresh ideas, meaningful conversations, and new connections.</p>
<div class="event-information" ><div class="details-heading" >THE DETAILS</div>
<div class="div" ><div class="div-2" ><div class="detail-label" ><div class="short-label" >DATE</div></div>
<div class="detail-text" ><div class="primary-detail" >Thursday, October 15</div>
<p class="secondary-detail" >6:00 PM – 8:30 PM</p></div></div>
<div class="div-2" ><div class="detail-label" ><div class="short-label" >PLACE</div></div>
<div class="detail-text" ><div class="primary-detail" >The Workshop</div>
<p class="secondary-detail" >123 Main Street, San Francisco</p></div></div></div></div></div>
<div class="registration-form" ><div class="div-3" ><div class="form-heading" >Save your spot</div>
<p class="form-description" >Fill in your details to register for the event.</p></div>
<div class="div" ><div class="div-3" ><label class="field-label" for="input-1">Full name</label>
<input class="input" placeholder="Enter your full name" type="text" id="input-1" /></div>
<div class="div-3" ><label class="field-label" for="input-2">Email address</label>
<input class="input" placeholder="you@example.com" type="email" id="input-2" /></div>
<div class="div-3" ><div class="field-label" >Ticket type</div>
<div class="input-2" ><div class="placeholder" >General admission · Free</div>
<div class="dropdown-indicator" >⌄</div></div></div></div>
<div class="register-button" ><div class="button-label" >Register for free</div></div>
<p class="confirmation-note" >You’ll receive a confirmation email after registering.</p></div></div>
</body>
</html>
```
```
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
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Bold", "weight": "700", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Bold";
  src: local("Inter-Bold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Regular";
  src: local("Inter-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-SemiBold", "weight": "600", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-SemiBold";
  src: local("Inter-SemiBold");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter-Medium", "weight": "500", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-Medium";
  src: local("Inter-Medium");
}
```
```
.registration {
  display: flex;
  min-height: 840px;
  align-items: flex-start;
  gap: 100px;
  padding: 88px 112px;
  position: relative;
  background-color: #fafaf8;
}

.registration .event-details {
  display: flex;
  flex-direction: column;
  width: 530px;
  align-items: flex-start;
  gap: 22px;
  position: relative;
}

.registration .event-category {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  position: relative;
  flex: 0 0 auto;
}

.registration .category {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #5649d8;
  font-size: 12px;
  letter-spacing: 0;
  line-height: normal;
}

.registration .event-title {
  position: relative;
  align-self: stretch;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #19253b;
  font-size: 52px;
  letter-spacing: 0;
  line-height: 60px;
}

.registration .introduction {
  position: relative;
  align-self: stretch;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #687388;
  font-size: 17px;
  letter-spacing: 0;
  line-height: 28px;
}

.registration .event-information {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 20px;
  padding: 24px 26px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
  background-color: #ffffff;
  border-radius: 16px;
  overflow: hidden;
  border: 1px solid;
  border-color: #e4e7ee;
}

.registration .details-heading {
  position: relative;
  width: fit-content;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #687388;
  font-size: 11px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.registration .div {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 20px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.registration .div-2 {
  display: flex;
  align-items: center;
  gap: 16px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.registration .detail-label {
  width: 52px;
  height: 52px;
  align-items: center;
  justify-content: center;
  background-color: #eeecff;
  border-radius: 10px;
  overflow: hidden;
  display: flex;
  position: relative;
}

.registration .short-label {
  position: relative;
  width: fit-content;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #5649d8;
  font-size: 10px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.registration .detail-text {
  flex-direction: column;
  align-items: flex-start;
  gap: 4px;
  flex: 1;
  flex-grow: 1;
  display: flex;
  position: relative;
}

.registration .primary-detail {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #19253b;
  font-size: 15px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.registration .secondary-detail {
  position: relative;
  width: fit-content;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #687388;
  font-size: 13px;
  letter-spacing: 0;
  line-height: normal;
}

.registration .registration-form {
  display: flex;
  flex-direction: column;
  width: 490px;
  align-items: flex-start;
  gap: 28px;
  padding: 36px;
  position: relative;
  background-color: #ffffff;
  border-radius: 20px;
  overflow: hidden;
  border: 1px solid;
  border-color: #e4e7ee;
  box-shadow: 0px 12px 32px #191e3f14;
}

.registration .div-3 {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 8px;
  position: relative;
  align-self: stretch;
  width: 100%;
  flex: 0 0 auto;
}

.registration .form-heading {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-Bold", Helvetica;
  font-weight: 700;
  color: #19253b;
  font-size: 28px;
  letter-spacing: 0;
  line-height: normal;
}

.registration .form-description {
  position: relative;
  align-self: stretch;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #687388;
  font-size: 14px;
  letter-spacing: 0;
  line-height: 22px;
}

.registration .field-label {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #19253b;
  font-size: 13px;
  letter-spacing: 0;
  line-height: normal;
}

.registration .input {
  height: 52px;
  padding: 0px 16px;
  position: relative;
  align-self: stretch;
  width: 100%;
  background-color: #ffffff;
  border-radius: 9px;
  overflow: hidden;
  border: 1px solid;
  border-color: #dadfe8;
  color: #9aa3b2;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  font-size: 14px;
  letter-spacing: 0;
  line-height: normal;
}

.registration .input-2 {
  justify-content: space-between;
  display: flex;
  height: 52px;
  align-items: center;
  padding: 0px 16px;
  position: relative;
  align-self: stretch;
  width: 100%;
  background-color: #ffffff;
  border-radius: 9px;
  overflow: hidden;
  border: 1px solid;
  border-color: #dadfe8;
}

.registration .placeholder {
  color: #19253b;
  position: relative;
  width: fit-content;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  font-size: 14px;
  letter-spacing: 0;
  line-height: normal;
}

.registration .dropdown-indicator {
  position: relative;
  width: fit-content;
  font-family: "Inter-Medium", Helvetica;
  font-weight: 500;
  color: #687388;
  font-size: 18px;
  letter-spacing: 0;
  line-height: normal;
}

.registration .register-button {
  display: flex;
  height: 54px;
  align-items: center;
  justify-content: center;
  position: relative;
  align-self: stretch;
  width: 100%;
  background-color: #5649d8;
  border-radius: 9px;
  overflow: hidden;
}

.registration .button-label {
  position: relative;
  width: fit-content;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #ffffff;
  font-size: 15px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.registration .confirmation-note {
  position: relative;
  align-self: stretch;
  font-family: "Inter-Regular", Helvetica;
  font-weight: 400;
  color: #687388;
  font-size: 12px;
  text-align: center;
  letter-spacing: 0;
  line-height: 18px;
}
```

## OUTPUT:
![alt text](image.png)


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
