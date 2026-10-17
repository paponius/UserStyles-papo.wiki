# DeAnnoy Options & Features

This collection includes dozens of **DeAnnoy** UserCSS (UC) tailored for specific site layouts. Their primary goal is to strip away visual clutter, remove aggressive reading interruptions, and maximize space efficiency.

> **Note:** Not every site requires all of these tweaks, and feature availability varies per style. However, if all Options are toggled OFF, no CSS overrides are injected. Options enabled by default represent the most universally helpful fixes for that site.

---

## 🚫 Primary Annoyance Targets

The features below are ordered from most annoying to most commonly implemented across styles:

### 1. Unstick Fixed Elements

Converts sticky, fixed-position elements (headers, logos, toolbars, and persistent icon buttons) back into normal scrolling elements. This reclaims precious screen space—especially on mobile and lower-resolution displays.

*(Note: Cookie banners and privacy popups are intentionally omitted here, as dedicated ad-blockers like uBlock Origin handle them more effectively).*

### 2. Article Body Interruptions ("More-Ons")

Hides intrusive inline breaks inside article text, such as recirculation blocks, promotional callouts, newsletter signup forms, and site subscription boxes (standard banner ads are left intact).

### 3. Hide Disguised Fake Articles & Recirculation Cards

Removes sponsored posts masquerading as editorial content and automated recommendation cards designed to trick readers into clicking unrelated marketing pitches.

### 4. *"Clean Article page - Distraction Free"*

An aggressive toggle that hides almost everything around the core article body. Designed for readers who want an environment free of tempting links and time-wasting sidebar detours.

### 5. Article Width & Text Column

Adjusts the width of the main article container on sites where the original text column is uncomfortably narrow or excessively wide.

### 6. Space Saver (Anti-"Modern" Padding)

Reclaims wasted space caused by modern design trends (excessive white space, oversized margins, and huge line gaps). Compresses padding for faster scanning, easier section jumping, and reduced scrolling.

### 7. *"Hide comments"*

Hides comment sections, especially on sites where comments render automatically without user interaction. Prevents accidental exposure to low-quality chatter, reduces clutter, and saves vertical space for those who do not read comments.

### 8. Compress Footer

Reduces the height and padding of page footers, making it easier to quickly scroll to the bottom of a page (e.g., to view author credentials or publication details).

### 9. Block Hover Menu Popups

Disables hover-triggered dropdown menus that accidentally open when moving the cursor across the page—blocking article content and forcing you to click away or hit `Esc`.

*(Because CSS cannot convert hover actions to click events, hover blocking is usually restricted to article pages while leaving navigation menus fully functional on homepages).*

### 10. Hide Pro & Login Features

Hides buttons or UI controls that require a paid subscription or account to use (which otherwise trigger login/paywall modals when clicked). This is a manual toggle intended for users who do not plan to register or subscribe.

### 11. Video Player Tweaks

* Removes dark overlays, gradient shades, and title boxes over videos.
* Relocates playback controls *below* non-fullscreen video frames so buttons no longer obscure the video content.
* Allows pausing a video to inspect a clean still frame without interface overlays.

### 12. Remove Image & Video Hover Overlay Shades

Strips dimming layers and dark overlays applied to images or thumbnails when hovered.

### 13. Hide Paywall Teaser Shades

Hides unreadable dark gradient fades and overlay prompts on paywalled articles. Replaces them with a small, clean red warning banner letting you know you are viewing a limited teaser.

*(Note: This does not bypass paywalls or unlock paid content).*

### 14. Element Rearrangement

Repositions secondary UI elements into logical, expected locations to improve site flow and create a cleaner layout.

---

## 🎨 Typography & Global Styling

For font adjustments, primary text sizing, line spacing, and color schemes, refer to the **Dark** UserStyle series or install the master **Global Config** style.
