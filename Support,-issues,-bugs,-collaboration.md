Here is the refined and updated version of the **Support, Issues, Bugs & Collaboration** wiki page.

I updated the title to be comprehensive, clarified the GitHub vs. USw workflow restrictions to guide potential contributors, integrated your coding guidelines, and incorporated relevant background details from your historical notes.

---

# Support, Issues & Collaboration

## 🐛 Support & Bug Reporting

If you encounter an unstyled page, unreadable text (e.g., dark text on a dark background), or a broken layout, please report it.

* **Major Site Redesigns:** If a style stops working entirely overnight, the target website likely deployed a major update. Check the style's **Options menu** first, as temporary notes or workarounds are often posted there.
* **Fix Timeline:** Severe readability issues are usually fixed quickly upon notification. Full site restyles take longer depending on available maintenance time, though contributions are always welcome.

### How to Get Help or Report Issues

* 🐙 **[Submit a GitHub Issue](https://github.com/paponius/UserStyles/issues/new):** Preferred for bug reports. Include the page URL, a screenshot with the affected area highlighted, and a brief description.
* 💬 **[Start a GitHub Discussion](https://github.com/paponius/UserStyles/discussions/new/choose):** Best for feature requests, general questions, or broad styling ideas.
* 🎮 **Discord:** Reach out via `@paponius` (DM or on the [UserStyles Discord Channel](https://discord.gg/KsbaWj8N)).

---

## 🤝 Collaboration & Contributing Code

Contributions, pull requests, and fixes from the community are appreciated!

### 🔄 Understanding the Repository Workflow

* **UserStyles.world (USw) is the Master:** The primary source for editing and publishing styles is USw (`[https://userstyles.world/user/papo](https://userstyles.world/user/papo)`).
* **Automated Sync:** GitHub Actions automatically syncs styles from USw to this repository. Direct Pull Requests to `main` cannot be accepted directly, as automated syncs would overwrite them.
* **Site Clones branch:** [Technical details](https://github.com/paponius/UserStyles/tree/site-clones) on how multi-site clones are automatically generated and synchronized across USw.
* **How to Submit Changes:**
1. **Option A (Recommended for small fixes):** Post your proposed CSS snippet directly in a **GitHub Issue** or **Discussion**.
2. **Option B (For larger changes):** Create a separate git branch or fork, make your edits, and open a Pull Request against that branch (or discuss it first in Issues). Once verified, the changes will be integrated upstream into USw.



---

### 📜 CSS Guidelines & Rules

When submitting fixes or proposed code, please adhere to these design principles:

* **Minimal Specificity & Lightweight Rules:** Target only what is necessary. Override original site CSS cleanly without adding unnecessary, overarching rule blocks.
* **No `!important`:** Do not use `!important` unless strictly unavoidable to override heavy inline styles.
* **Use Existing Variables:** Maintain consistency with existing CSS variable structures (`--text-primary`, `--text-secondary`, `--bg-color`, etc.).
* **Focus over Perfection:** Prioritize comfortable reading, high text contrast, and essential layout fixes over exhaustive redesigns of deep, rarely visited sub-pages or menus.
* **Discuss Large Changes First:** Start a **Discussion** before attempting major structural refactors or overhaul projects.
