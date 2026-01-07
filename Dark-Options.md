
### UserStyle Options
#### Text Primary
Text color of the main content. The body of an article page, text of cards, other significant text.

#### Text Secondary
Less significant text. Something which can be skipped while reading the main content.

#### Headline
The headline of an Article page. Also a card can have a headline, but only if there is additional text on such card.

#### Headings
Labels of page sections, also headings within the article.


#### Background color
There are three types of Background color/pattern used in these US.  
1. `Background`: color or pattern. Used for empty parts of a web page.  
2. `Text background`: color or pattern. Background for the main text of a page. Parts which a visitor spends most time reading.  
3. Section background: Encloses elements of the same group together.  

First two can be fully customized. To a different pattern, a color, or nothing - transparent.  
Section background can't be changed, it's mostly fixed to 30% transparency. In some cases a tint of such group can be changed.  

When _Background_, or _Text background_ is set to _Custom_, the value of the `background` property can be entered in _Custom Background_ and/or _Custom Text Background_.  
[See background property.]([url](https://developer.mozilla.org/en-US/docs/Web/CSS/background))

##### Background image type
When a background is an image. This Option chooses if the image should be shown just once, or the space should be tiled with repeating patters of the background image.

##### Background image attachment
When a background is an image (or a pattern made from an image), should the background scroll with the page content, or stay fixed.
On some (newer) US, for this option if() function is used. This function is today supported only on Chrome. Firefox will ignore this Option.

#### Text Primary size, Text Primary line height, Text Primary font
_Primary_ here means the content of an Article page. It's only a subset of Text Primary (color).  
Changing the line height will also change the spacing between paragraphs on some sites.

#### Custom Text Primary font
Only applicable when _Text Primary font_ is set to _Custom_. enter value for ["font-family" property](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family). The default value which can be seen in this Option, is the same as the _Default_ value within the _Text Primary font_ Option.  
For font names including spaces, use double quotes. This will not load a font. Used font must either already be loaded by the web page, or installed in the Operating system. Fonts present within the _Text Primary font_ Option are basically most of all universally available fonts.


#### Link color, Visited link color, Link color hover
Links within an Article content.

#### Text insignificant ("Dark")
Text repeatedly used on all pages. Something a frequent visitor ignores while reading a page.

#### Text lead
"lede" of an article. The first, most significant paragraph of an article.

#### Text deck
"dek" is a more detailed secondary headline of an article.

#### Text byline
The by-line is mentioning the author/source, date and location.

#### Text breadcrumb
On various sites, these are also called Tags, Trending, Sections, ...  
The breadcrumb color is also used on links leading to a breadcrumb. This is handy while reading an article. Link color means there are more details on a specific topic. It leads to a connected article, or external web page. Breadcrumb color on a link means, the linked page only contains articles grouped in the same general topic. This is usually a honey-trap, used to recirculate (recycle) the visitor.

#### Styled Quote
Optionally present on some UserStyles. The color is service specific. i.e. Blue border for twitter. This might only be visible if browser is set to not allow external content. Otherwise a twitter tweet would be shown in an iframe from twitter.com, ignoring the blue border option.

##### ADs background color
Frame ADs in a color shade. This makes ADs, specially those trying to mimic an article story stick-out. Text on ADs may not be readable with other than white background color (see ADs below).

The practice of using a pattern for page background and text background, instead of a solid color has an important purpose of not hypnotizing the reader. They do help to stay on the line and in focus. The negative effect of solid background and sharp contrast of a text on people reading it is a proofed concept.  
