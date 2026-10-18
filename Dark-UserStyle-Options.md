*Dark* UserStyles feature a standardized customization menu powered by CSS variables. You can adjust these settings individually per website in the Stylus extension menu, or control them centrally across all installed styles using the master **Global Config** style.

---

## 🎨 Text & Color Options

* **Text Primary:** Color of the main article body, cards, and primary reading content.
* **Text Secondary:** Color for secondary or supplementary text that can be skipped during a quick read.
* **Text Insignificant ("Dark"):** Dimmed color for repetitive UI elements, footers, or metadata that frequent readers usually ignore.
* **Headline:** Styling for the main article title (and card headlines, provided the card contains extra body text).
* **Headings:** Labels for page sections, section titles, and subheadings ($h2–h6$) within an article body.
* **Text Lead:** Color for the article's *lede*—the introductory paragraph summarizing the story.
* **Text Deck:** Styling for the *dek*—a secondary sub-headline offering additional context beneath the main title.
* **Text Byline:** Color for metadata containing the author, publication date, time, and location.
* **Text Breadcrumb & Tags:** Applied to section tags, categories, and topic labels.
* **Smart Navigation Visual Aid:** Links pointing to specific, in-depth articles use standard link colors. Links pointing merely to general topic/category pages share the *Breadcrumb* color, helping you identify and avoid recirculation "honey-traps" designed solely to keep readers browsing.



---

## 🔗 Links

* **Link Color:** Standard hyperlinked text inside article bodies.
* **Visited Link Color:** Restores distinct styling for previously read articles (often hidden by modern site designs) so you know what you have already clicked.
* **Link Color Hover:** Color state when hovering over links.

---

## 🖼️ Backgrounds & Reading Aids

> **The Purpose of Background Patterns:**
> Using subtle patterns instead of flat solid colors acts as a visual guide. It reduces glare, prevents eye fatigue, and helps your eyes track lines accurately without losing focus during long reading sessions.

There are three main background layers across these styles:

1. **Background:** Color or pattern applied to empty margins, sidebars, and outer page areas.
2. **Text Background:** Color or pattern placed directly behind the main article container where reading focus is concentrated.
3. **Section Background:** Grouping boxes that enclose related UI elements. This layer is fixed at ~30% opacity to visually group items without cluttering the screen.

### Background Customization

When setting *Background* or *Text Background* to **Custom**, you can supply any valid CSS [`[background](https://developer.mozilla.org/en-US/docs/Web/CSS/background)`](https://developer.mozilla.org/en-US/docs/Web/CSS/background) string.

* **Background Image Type:** Choose between displaying a custom image once (`no-repeat`) or tiling it across the viewport (`repeat`).
* **Background Image Attachment:** Sets whether the background image scrolls with the page (`scroll`) or remains stationary (`fixed`).
*(Note: Advanced dynamic logic using CSS `if()` for this setting is currently supported on Chromium browsers; Firefox will fall back to default behavior).*

---

## 🔤 Typography & Text Sizing

* **Text Primary Size / Line Height / Font:** Adjusts typography specifically for the main article body. Increasing line height also comfortably expands spacing between paragraphs.
* **Custom Text Primary Font:** Active when *Text Primary Font* is set to **Custom**. Input a valid [`[font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family)`](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family) string (use double quotes for font names containing spaces, e.g., `"Courier New"`).
* **Important Note on Fonts:** UserStyles do not load external font files. Custom fonts must either already be embedded by the target website or installed locally on your operating system.



---

## 🛠️ Special Features & Ad Policy

* **Styled Quote:** Formats pull-quotes or embedded social quotes with distinct site-matched borders (e.g., brand-specific accents).
*(Note: Only visible if third-party content/iframes are blocked or disabled by your browser).*


### Ad Policy & Standard Ads

Standard ads are **not** removed by *Dark* and *DeAnnoy* UserStyles for two main reasons:
- **Supporting Content Creators:** Ads fund the websites and creators providing content. General ad removal is not supported by these styles — adjustments are only made when ad implementations are overdone and make the page content unusable.
- **Focused Scope:** Avoids combining general ad-blocking into styling packages.

**Exceptions for Annoying & Nefarious Ads:**
- **Annoying Ads:** Banners or elements sticking to the screen or hiding content are unsticked to scroll naturally rather than hidden entirely.
- **Nefarious Ads:** Ads imitating news articles, promoting misleading health treatments, or pretending to be respected news outlets are targeted for removal or hiding via *DeAnnoy* options.


**Ad Styling & Formatting:**

* **Ad Background Color:** Adds a distinct background highlight behind advertisement containers to prevent sponsored content or disguised ads from blending into the editorial text.
* **Ad Readability Warning:** Highlighting ads with custom backgrounds may occasionally make poorly coded, third-party iframe ads unreadable (e.g., hardcoded black text rendered over a dark background). These edge cases are intentionally left unadjusted to preserve lightweight style rules.

### More-On / Recirculation Cards & Readability
- **Unstylable Cards:** Certain cards in "more-on" or recirculation sections cannot be dark-styled due to layout limitations. The style attempts to restore a light background or exclude them entirely from dark styling.
- **Hiding Options:** *DeAnnoy* provides options to hide these blocks or specific sponsored items. Readability is maintained on a best-effort basis and issues are fixed upon user reports.
