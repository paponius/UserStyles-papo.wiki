# Addendum & Historical Notes

This page captures historical context, background philosophy, and technical design notes migrated from earlier project documentation.

---

## 🎯 Design Philosophy & Purpose

The primary goal of these *Dark* and *DeAnnoy* styles is to ensure **comfortable reading and quick visual orientation**.

* **Functional Color Scheme:** Rather than flattening all elements into a uniform shade, specific colors are preserved or restored to convey meaning:
* **Smart Links:** Distinct colors differentiate links pointing to specific articles versus general category pages or section tags.
* **Visited Links:** Restores standard browser visited-link colors (often hidden by modern site designs) so you know what you have already read.
* **Headings:** Separate colors are used for main headlines versus secondary sub-headings to create a clear reading hierarchy.


* **Minimalist Maintenance:** Styles avoid changing every minor layout detail, focusing strictly on high-impact reading areas. Keeping styles lightweight ensures long-term continuity and easier updates when target sites change.
* **Contrast & Eye Strain:** Standard settings prioritize readable contrast (light text on dark backgrounds) while avoiding eye fatigue.

---

## 📱 Resolution & Mobile Support

* Styles marked with `[m]` in their description include rules for mobile layouts and responsive page widths.
* Lower-resolution testing is ongoing, with wider mobile support planned as browser extensions evolve on mobile platforms.
* When site CSS indicates that a rule applies only to specific resolutions, the style respects those original media query bounds.

---

## 💡 Advanced Customization (CSS Overrides)

Advanced users who want to customize variables globally or override specific rules without losing update compatibility can do so via Stylus:

1. Create a new personal style in Stylus and assign the same `@-moz-document` target as the original style.
2. Define only your custom `:root` variable overrides in this new style.
3. In Stylus, navigate to **Actions > Style Injection Order** and move your custom style **above** the installed style.
4. When the main UserStyle updates, your custom variable overrides will remain intact without needing manual re-application.

---

## ⚖️ License & Compatibility Note

* **License:** These UserStyles are published under **CC BY-NC-SA 4.0** (Attribution-NonCommercial-ShareAlike).
* **Incompatibility:** Commercial exploitation of these styles (including usage via ad-supported tools like *Stylish*) is strictly prohibited by this license.






---

# old old

There are two types of UserStyles in this collection. Name of one always starts with *Dark*, the other with *DeAnnoy*.  
They work together or independently.  
*Dark* UCs use nearly identical Options and the same selection of colors. Thanks to that it's possible to create a "sub-style" which can change an Option for all 40+ targeted web sites in one step.

*Dark* UserCSSs are completely customizable. They can even be set to black and white only.  
Besides custom colors, they also add some features to a web page content.  



*DeAnnoy* UserCSSs usually offer an Option to un-stick headers, make article text wider, rearrange or hide objects on a site.  
see: https://github.com/paponius/UserStyles/blob/main/DeAnnoy/DeAnnoy.md

Note, that the look used in a thumbnail preview is just a default setting (3). This can very easily and completely be changed in Options.  
There might be three reasons for a user to seek a change of the usual style of the web page, with black text on white background.  
1. Page is too bright. Hurting the eyes.
2. Page is not clean, uniform.
3. The page is hypnotizing and is hard to keep focus while reading."

Here is an example how Wikipedia would look, for each of these points, with a change in Options done by just a few clicks.  


Despite the customization, the *Dark* theme must stay "dark". That is lighter text on darker background.  
The reason the primary text color can be changed (from white) is to have less contrasted text if desired. But the text color should remain whitish.  

[m] in the description of a style from this set means it also covers mobile version of a page, and/or various page width. Without the [m] in the description, the result is uncertain.

#### Main purpose of these UserStyles
Dark Styles I create are primarily made for the purpose of comfortable reading and fast orientation.  
Color of elements is not removed or made uniform, on the contrary.  
e.g. Links. Special color is used for links to a page section (tags) vs links to a specific article. Color for visited links is added back where the site removes it.  
Separate colors are used for main heading/headline and sub-heading.  
Despite that, if someone prefers "clean" mode, these colors can be made uniform.



#### Description of some of my Styles:  
[Dark BBC](Dark%20BBC/description.md)  
[Dark Wikipedia](Dark%20Wikipedia/description.md)

The main problem with _styles_ is, they tend to stop working over time. This is because the site they are made for does change
and the maintainer does not have time to keep updating the style.  

In this set of _styles_ I try to keep a _style_ as simple as possible, not changing every small detail, but only those that matter the most.  
This way I can keep up with fixes to all my _styles_.  
I use these _styles_ myself since 2017, so there is some warranty of continuity.  
I have tens of _styles_ and plan to share majority of them.  

### ADs
Standard ADs are not removed by *Dark* and *DeAnnoy* UserCSS.  
For two reasons. I don't want to support general AD removing. And to follow a practice of not combining multiple purposes into one package.  

The exception are annoying and nefarious ADs. Such can be disabled in *DeAnnoy* UC.
I consider annoying ADs to be those sticking on the screen, or hiding page content until dismissed. I try to unstick them, not hide them.  
Nefarious ADs imitate a style of a news article. They look or even say they are relevant to the news article, but they never contain what was promised they would.  
Opening them results in wasted time or even being mislead about some health treatment as they try to pretend they were written by some respected news outlet.  
Sometimes these AD providers mix such ADs with real related stories. In some *DeAnnoy* UC there is an Option to only hide ADs from such blocks, in some only to hide whole more-on sections.

more-on cards not dark-styled or unreadable  
Some cards on moreon sections mentioned above can't be styled. I try to return light BG for them, or just exclude those sections from dark styling, while offering an Option to hide them in *DeAnnoy*.  
As I myself have them disabled, I rarely check if text on them is at least readable, but I would fix an issue with them if reported.


### Features
Dark _Styles_ I use for news media and similar sites have these common features:  
No bright colors. Easy on eyes. No white background, bars or blocks in and around main article.  
High contrast. No dark text on dark background as many _styles_ do, but bright white on nearly black.  
A special color for _visited_ links. Like good old web does by default, so you know what you've already read when another article is referenced in an article.  
Main colors can be changed on all styles in _Configure_ of the _style_.  
Sometimes the header is restyled. Specially if the original is using bright colors.  
#### Resolution
How Styles perform in lower resolutions is not tested for now.  
But there is a plan to support lower widths. Specially if Stylus will be made available in Firefox mobile, or Chrome will allow plugins in mobile browser.  
For now, if it's obvious from original site's CSS that a rule which is being overrid applies only to certain resolution, I try to keep the overridden the same way.

### Minus
The style might not always look very fancy.  
If you go deeper in a site, the styling might not work. e.g. menus, sharing features, featured articles.  
If you find a text which is not readable, e.g. white on white background, or dark on black, report it and I'll fix it,
but I'll not be adding a complete site style overdo.  
I don't use ADs. They are not styled, as I don't see them. I will not be adding add blocker to any of my _styles_. But if there is an AD banner too bright,
you can ask me to _style_ it to a darker version.

### The theme
I use a common _Configure_ header and scheme.  
You can use the _Configure_ in the menu of Stylus to change main colors. That setting will survive most updates.  
Not always are all options in _Configure_ working, because I just copy one over, to ease the maintenance of so many _styles_,
but not always add rules to support all options from the _Configure_. Though the plan is to implement all options in time.  
The background pattern and part of the header code was taken from: https://github.com/StylishThemes  

### Advanced customization
Advanced users could also override variables in :root section of my _styles_, to customize the style even more. To do that, create your own style, use the same @-moz-document
and define just the :root section only with rules you want to override. Then use **Actions > Style Injection Order** in Stylus plugin Options, to place your _style_ above mine.
When site changes and I'll update my _style_, your override rules will still work and you don't have to do anything to keep the site as you like it.  

### Reporting problems
There might be unstyled elements, as I have various site customizing gadgets. Not just AD blocker.  
I try to disable them sporadically to check how the site would look for others. But not always and not thoroughly.  
If you see an element which is particularly intrusive by its brightness, please file an Issue, make a screenshot and add a description.  
If you want, you can make a fix yourself and push a merge. I'll accept, but later will probably edit your edit anyway. So expect that in advance and don't be upset.  

### Stylish trick
Stylus was "forked" from Stylish. In another words Stylus is a new version of Stylish.  
The change in name was necessary because Stylish, along with its domain, user styles and user base was sold to a profiteer, who turned the Stylish extension into a virus.  
Stylus started where Stylish left off and it's without any undesired "features".  

*Dark* and *DeAnnoy* styles from this collection do not work with the evil Stylish. That is on purpose.  
Also, the licence of these UserStyles is not compatible with Stylus plugin. You can't use it legaly in Stylish plugin. It's CC BY-NC-SA 4.0, (non-comercial) and Stylish is making money on exploiting its users and misusing user created content commercially.  

If you use **Stylish**, change to **Stylus**, you can keep all styles you have and use more sources for even more _styles_.  

### GIT
All styles using this look-alike theme are located 
Styles using Around 40 indistyles are not here in git now.  
They are for now only in USw repository: https://userstyles.world/user/papo  
Use **Issues** here in Github to report a problem.  

If you really really want to fix a _style_, you can commit the whole css file here and I'll manually link it or copy it to USw Store.  
The rules are: Maintain principles mentioned above. Use existing code style. Overload original site css where possible, do not use !important,
do not style insignificant details or not easy reachable page, use variable where appropriate.
To save your time, discuss in _Issues_ section before, to be sure the commit won't be discarded.

I am still trying to find / waiting for a good work-flow solution.  
Maintaining a style could be time demanding as the styled site can change often.  
What I do is, when I see a problem, I'll fix it in Stylus web editor.  
It then offers a way to upload to userstyles.world by a press of a button. But I can't get them here to git auto-magically.  
We can link styles in userstyles.world to git, and they're updated when a style in git updates, but not the other way around.  




[What is Stylus and what else is there.](https://github.com/paponius/UserStyles/wiki/Addendum#stylish-trick)  
