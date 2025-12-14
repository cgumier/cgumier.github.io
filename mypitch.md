---
title: "Area Numero 6 Milano"
subtitle: "Web Communication Project"
author: "Cecilia Gumier"

---

## What is this website?

It is a website for **Area Numero 6**,  
a modern hair salon in the center of Milan,      
which currently does not have an official website.

![](whatis.jpg){width=60%}

---

### Why I chose this project? 
I personally know this salon, and I always felt that a website would be extremely useful to check services, prices, opening hours and the general atmosphere.  
Since these details were not available online, I decided to **design a complete, clear and modern website** that could fill this gap.

---

### Which are the project goals? 
- Present the salon, its style and atmosphere  
- Show services and price range  
- Display salon products and gallery  
- Help visitors find contact details and directions  

![](coppia1.jpg){width=45%}  ![](coppia2.jpg){width=50%} 

---

## What's my target audience?

The website is designed for:

- Existing clients of Area Numero 6 
- New potential clients who can now check the salon's services online
- People looking for a hair salon nearby  
- Visitors who want quick, clear information such as:  
  - services  
  - prices  
  - opening hours  
  - contact information

---

## Overall page structure

1. Navigation bar  
2. Hero image  
3. About the salon
4. Services
5. Products (interactive)  
6. Gallery (carousel)  
7. Theme selector (Christmas mode)  
8. Contact & map  
9. Opening hours  
10. Useful information  
11. Footer  

---

## Technologies used

The project combines different web technologies to create a complete and interactive user experience.

---

### HTML
- Page structure
- Sections, headings, lists
  
---

### CSS
- Layout
- Colors
- Hover effects

---

### JAVASCRIPT
- Interactivity
- Theme switch

---

### BOOTSTRAPT
- Navbar  
- Grid system  
- Carousel  

---

## HTML Example 

![](htmlexample.jpg){width=60%}

---

This example shows a part of the *Useful information* section.

It includes:

- a semantic `<section>`
- an internal anchor `id` for navigation
- heading `<h2>` to define title of the section
- an unordered list styled via CSS
- `<strong>` to highlight key words
- emojies added using W3Schools 

--- 

## CSS Example 1  - Hero section

![](hero.jpg){width=60%}

---

### How the hero works

- Background-image in CSS
- Flexbox for centering
- Full viewport height

---

## CSS Example 2 - Custom service boxes

![](servicebox.jpg){width=60%}

---

### How the service boxes work

- Hover animation: 
  
when the cursor moves over a service box, it gently shifts upward and increases its shadow, giving visual feedback to the user

---

## JS Example 1 - Products

![](js.jpg){width=60%}

The product section uses **JavaScript** to show/hide descriptions when an image is clicked.

---

### JS logic – visual example

How it works:

- Each product image has a `data-product` attribute  
- JavaScript reads this attribute  
- When clicked, the matching `<div>` becomes visible or hidden 

JavaScript detects which product is clicked through the dataset attribute and toggles the visibility of the corresponding description.

---

## JS Example 2 - Theme switch + cookies

![](js2.jpg){width=50%}

The site includes a **Christmas Theme mode** that changes: 

- background colors
- text colors
- navbar
- footer

---

When the user clicks “Christmas Theme”:

- A CSS class `theme-christmas` is added to `<body>`  
- The entire color palette changes 
- A **cookie** is saved with the theme name  
- On subsequent visits, the selected theme is automatically restored 

---

## BOOTSTRAP Example - Carousel 

![](carousel1.jpg){width=50%}

---

The gallery uses the **Bootstrap Carousel component**.

Features:

- Automatic slide rotation  
- Manual controls (previous / next)  
- Responsive full-width images  

--- 

## Project choices 

- Images are kept in the root folder to ensure stability during Pandoc and Reveal.js conversion.  
- In a production environment, assets would be organized into dedicated folders.

---

## Conclusion

My website for **Area Numero 6** aims to:

- present the identity and atmosphere of the salon  
- offer clear and well-organised information  
- include interactive elements to improve the user experience  
- show that I can combine **HTML**, **CSS**, **Bootstrap**, and **JavaScript**

This project allowed me to apply what we learned in class to a real use case.

---

## Thank you for your attention!


---