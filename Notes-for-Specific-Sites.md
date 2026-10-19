# 🌐 Wikipedia

## ⚙️ Recommended Native Settings

When using the **Dark Wikipedia** UserStyle, set Wikipedia's native theme setting to **Color (beta): Light**.

> **⚠️ Avoid Native Dark Mode:**
> Wikipedia's native *Color (beta): Dark* uses aggressive CSS rules (including heavy use of `!important`). This forcibly dims all images, strips away functional background colors crucial for context, and breaks custom UserStyle overrides.

---

## 🧩 Design Philosophy & Technical Limitations

Unlike standard websites, Wikipedia functions technically like a multi-user hosting service. Pages are built by thousands of individual contributors using custom inline styles, language-specific templates, and even localized CSS class names.

A 100% dark, issue-free CSS-only style for Wikipedia across all languages is technically unfeasible because:

1. **Context Loss:** Completely forcing dark backgrounds across all elements strips away meaningful color-coding (e.g., data tables, maps, and status indicators where background color conveys information).
2. **Template Complexity:** Thousands of templates exist across different language editions, each evolving independently.
3. **Performance:** Creating individual overrides for every inline color variation would inflate the style file size into tens of megabytes.

---

## 💡 How This Style Handles Wikipedia

Instead of flattening all colors into a single solid dark shade, this style uses **lightness-reversed colors** for recognized templates and data tables:

* **Preserves Data Context:** Keeps functional color distinctions intact while making the page comfortable for dark-mode reading.
* **Known Edge Case (Color Legends):** On some tables, lightness-reversing data cell colors may cause a mismatch with unstyled color keys or legends (e.g., a legend symbol showing light blue while the table cell uses lightness-reversed dark blue).
* **Quick Workaround:** If you encounter isolated unreadable text due to custom inline styling, highlight/select the text with your cursor to read it, or report repeated issues on GitHub.


# 🌐 W3Schools

## ⚙️ Required Native Setting

The native page theme **must be set to Dark Mode** for this UserStyle to function correctly.

![W3Schools Dark Mode Toggle](https://github.com/user-attachments/assets/4986ce82-1202-419d-bad1-3a559cfb8f9c)

> **⚠️ Required Action:**  
> W3Schools does not automatically follow system-level color scheme preferences. The site remains in Light Mode by default until manually toggled using the header mode switch.

---

## 🧩 Version History & Design Logic

* **Version 1:** Originally targeted the native Light Mode. However, switching W3Schools to native Dark Mode caused element conflicts and unreadable text.
* **Version 2 (Current):** Completely rebuilt to target **native Dark Mode exclusively**.
* **Light Mode Support:** Native Light Mode is left unstyled in its original state, allowing seamless toggling between Light Mode (daytime) and styled Dark Mode (nighttime).
