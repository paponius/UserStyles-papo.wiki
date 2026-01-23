# Wikipedia

When using this style, the recommended setting on the Wikipedia page itself is the *Color (beta): Light*.  
The *Color (beta): Dark* is an attempt by Wikipedia to fix the oversight when Wikipedia was designed without Day/Night switch functionality.  
It does some horrific things. Shading all pictures, removing color backgrounds, sometimes crucial for context, adding some generic rules with !important, which use to break this UserStyle.

## Wikipedia Limitation
When there are some small unreadable parts, use mouse to select such parts to read them.  
If it's an issue repeating itself on multiple pages, report it here.  
Wikipedia differs from a common web site in it's being from technical perspective basically a web hosting service.  
Every page is made by different authors and they are allowed to use any colors they desire, or even redesign parts of the page.  
This is multiplied by all languages the page is available in, where translating authors often chooses yet another color.  
It is why there must be a compromise between total dark customization and preservation of shade and color variety for various elements on a page.  

It is not feasible to make Wikipedia 100% dark and without issues.  
- From maintenance-time perspective
- For practical reason of the Style file being tens or hundred(?) MB in size if all variations of colors are covered.

Though there are ways:  
- Using a script, which would calculate lightness-inverted colors, changing both BG and text colors to keep some contrast.
- Changing all text background colors to dark. This method is used by the other UserStyle. Also the attempt by Wikipedia itself for a dark mode does this in part.  
  Big problem here is, sometimes the information context on a page is represented by the color. e.g. A table with different BG colors for different data. Be that all unicolor dark, the information is lost.  

Often wiki pages use a template. In a template the style is more predictable and so pages which use them can be styled safely.  
But there are still hundreds of templates, and they can be edited and changed too.  
Moreover, a template can be very different for different languages.  

Some elements do use class names. More are added recently. But for some reason these are localized! This is worse than nothing.

So a style for Wikipedia, using only CSS will never be perfect.  
Most styles, or all of them, will just change a table heading and data entry to certain color.  
In this Userstyle, I try to style templates I encounter, keeping a difference in coloring. Colors are lightness-reversed.

Still there are issues, where colors are reversed in a table this way and there is a *legend*, description, a cheat-sheet, showing what data each color represents, but color symbols in this *legend* are not re-styled. So e.g. it will show that light-blue represents rivers, but in table the color is dark blue.  
