# HTML & CSS — Dev Weekends Notes
by Wajiha Khan

## 1. what is HTML ?

HTML ka full form hai Hypertext Markup Language = yeh web pages banane ki language hai.

Ek important baat: HTML ek markup language hai, programming language nahi. Matlab isme koi logic nahi hota , no if/else, no loops. Hum bas browser ko "mark" karte hain ki content kaise structure hona chahiye, aur browser khud render kar leta hai.
HTML elements se bani hoti hai  har element browser ko batata hai ki content kaise dikhana hai.


## 2. Semantic HTML

Pehle log sab kuch <div> aur <span> mein daal dete the. Kaam toh ho jaata tha, but problem yeh thi ki in tags se content ke baare mein koi info nahi milti = na developer ko, na browser ko, na Google ko.
Semantic elements clearly describe karte hain ke ander kya hai = jaise <header>, <nav>, <main>, <section>, <footer>, <article>.
3 bade fayde hain semantic HTML ke:
- Developer ko pata chalta hai kis tag mein kya data hoga
- Search engines ko page ka structure samajh aata hai → better SEO
- Screen readers visually impaired users ko navigate karne mein help karte hain



## 3. what is CSS ?

CSS ka full form hai Cascading Style Sheets = yeh HTML document ko style karne ki language hai.

CSS bhi ek stylesheet language hai, programming language nahi. Isse hum control karte hain layout, spacing, colors, fonts, sizes basically poori look & feel.
CSS ka basic kaam hai: HTML element select karo → style apply karo.

Do main questions hote hain jab CSS likhte ho:
1. Main kaunsa HTML element select kar raha hoon?
2. Main usse kaise style karna chahta hoon?


## 4. CSS Box Model

Yeh ek concept hai jo poori CSS ki foundation hai. Browser mein har HTML element ek rectangular box ki tarah treat hota hai.
Is box ke 4 parts hote hain (andar se bahar ki taraf):

- Content — actual text ya image
- Padding — content ke andar ki breathing space
- Border — dikhne wali boundary
- Margin — element ke bahar ki space, doosre elements se door rakhne ke liye
e.g: box-sizing: border-box 

## 5. CSS Inheritance

Kuch CSS properties parent element se automatically child element mein aa jaati hain  jaise font-family, color.

Kuch properties inherit nahi hoti — jaise margin, padding, border. Har element ke liye alag set karni padti hain.


## 6. CSS Flexbox 
Flexbox ek line mein items arrange karta hai. Ya toh row mein (horizontally) ya column mein (vertically). Bas ek direction, ek time pe. Isliye isko 1-dimensional kehte hain.

Activate karna itna easy hai:
css
.container {
  display: flex;
}
Real life example: Navbar ke links, hero section ke buttons, footer ka layout  yeh sab Flexbox se karo.
Sabse zyada use hone wali properties:
flex-direction = Items kis direction mein jayenge row,column
justify-content = Main axis pe spacing/alignment center, space-between, flex-start |
align-item =Cross axis pe alignment (perpendicular) center,flex-start,stretch
gap= Items ke beech space 16px,1rem
flex-wrap= Items ek se zyada line mein jayein ya nahi wrap,nowrap` 

justify-conten aur align-items= justify = main axis (jo direction set ki ho), align = usse perpendicular direction.


## 7. CSS Grid 

Grid thoda powerful hai = yeh rows aur columns dono ek saath handle karta hai. Isliye isko "2-dimensional" kehte hain. Flexbox ek line tha, Grid poora table jaisa structure hai.

Activate karna:
css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr); /* 3 equal columns */
}
Real life example: Skills cards section, project cards gallery, dashboard layout = yeh sab Grid se karo.
Flexbox vs Grid  kab kya use karein

| Situation                            | Use |
| Navbar, header buttons, footer       | Flexbox |
| Card gallery, dashboard, page layout | Grid |
| Items ek line mein                   | Flexbox |
| Items rows + columns dono mein       | Grid |

1 direction = Flexbox, 2 directions = Grid.

## 8. Positioning — Absolute vs Relative

### Normal flow kya hota hai?

By default, elements page pe ek ke baad ek aate rehte hain = jaise paragraphs. Isko normal document flow kehte hain.

### position: relative

Elementnormal flow mein rehta hai=apni jagah occupy karta hai. Lekin top, left, right, bottom se thoda shift kar sakte ho apni original position se.

css
.box {
  position: relative;
  top: 10px;   /* 10px neeche ho gaya apni jagah se */
  left: 20px;  /* 20px right ho gaya apni jagah se */
}
### position: absolute

Element normal flow se bilkul bahar nikal jaata hai = doosre elements usse ignore karne lagte hain, jaise woh exist hi nahi karta. Yeh khud ko place karta hai nearest **positioned ancestor ke corners ke relative (jis parent ka position: relative ho).
css
.parent {
  position: relative; /* anchor bana diya */
}

.badge {
  position: absolute;
  top: 10px;
  right: 10px; /* parent ke top-right corner mein */
}

Jab bhi position: absolute use karo = parent ko position: relative dena zaroor lagao. Warna element poore browser window ke corner se position lega, jo almost kabhi nahi chahiye hota.

## Quick Summary 

| Concept       | means 

| HTML          | Page ka structure = markup language, no logic 
| Semantic HTML | Meaningful tags jo content describe karein 
| CSS           | Styling language = select karo, style karo 
| Box Model     | Content + Padding + Border + Margin = har element 
| Inheritance   | Kuch properties parents se aati hain, kuch nahi 
| Flexbox       | 1D = ek line mein items arrange karo (row ya column) 
| CSS Grid      | 2D = rows + columns dono ek saath manage karo 
| Relative      | Flow mein rehta hai, apni jagah se shift hota hai 
| Absolute      | Flow se bahar, positioned parent ke corner se place hota hai 

