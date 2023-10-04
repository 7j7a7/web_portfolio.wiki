♡ ∩_∩ 
  („• ֊ •„)♡
|￣U U￣￣￣￣￣￣￣￣￣|
|Report explaining code:     |   
￣￣￣￣￣￣￣￣￣￣￣￣

Requirements:
Has to be on one page
Link to socials
Portfolio


As the portfolio had to be on one page I tried to make a one page scroll website where I could have multiple sections in a single page rather than having multiple pages.
Used a normal html template where each section was in a separate div tag with an ID for each part of the page (4 parts). The buttons would go to the section with the ID as i put the id in the href attribute instead of linking it to another page.
I changed the scroll behaviour to smooth as i didnt want a sudden move to the next page and wanted to give the user the feel of scrolling through a page.

And i fixed the issue with the text by removing ‘position:absolute;’ because it misaligned on bigger screens (sometimes) and just positioned it using percentages, tested it by going to developer tools and viewing it on different monitor sizes.

Used soft colours and started by using different colours for each section so i could make sure it was scrolling down to each section but i liked it so i kept it that way.
/)/)               (\(\
( . .)            (. . )
( づ   Dictionary : ⊂ )


_**css:**_
> * ‘.’ calling a class
> * ‘#’ calling by id
> * Font-size for font size
> * 100vh (viewport height) 100vw (viewport width) used cause 100% wasn't scaling right and i wanted it to fit the whole body
> * Media queries ,@media screen used to scale to different screen sizes (2 options to scale to bigger screen and smaller browser (so layout changes when browser resized smaller)) the default css fits to my laptop.
> * Border-radius- to round corners for socials buttons and used two values when messing around with the shape to make the shape for the navigation buttons.
> * Overflow is used when making an image scrollbar, if the div is too small to contain all elements it adds a scrollbar , set to auto so it does it when necessary.
> * Padding, top,bottom and margin to position the elements and give space between buttons and position search bar.
> * Height and width to set image
> * Opacity-sets transparency used for images to make them less harsh against the background
> * background-color- to set background of buttons and webpage, ‘transparent’ used to make button background transparent.
> * Float: left/right- to move elements to a side and added padding so it isnt completely to one side of the screen and theres some space.
> * Text-align to align the text
> * Text-decoration: none - so the text in the anchor tag <a> doesn’t have an underline.
> * Color set to inherit so the elements are the same color as the div its in

> * Font-family- set the font (i imported fonts from google fonts)
> * Hover- so the element properties/style can be changed while being hovered on e.e button colours
> * Position:absolute (to set location exactly), and relative
> * Border- to style border, ‘solid’ is a style for the border e.g double, groove.


_**Html:**_
> Hr- creates a rule (line)
> Link tag to link to stylesheet css
> Nav tag to define navigation elements instead of using button tags that move to different sections
> Button to create button on socials section 2.
> Img for image 
> P for paragraph to write info and to leave gaps
> Br for break (space) between elements




