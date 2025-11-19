### **Goal**

Style the `user-account-zoo` component so the animal list looks clean and responsive.

---

### **Step 1: Why Styling Matters**

Your template renders the structure, but without CSS, it looks plain. We’ll:

- Import shared styles for consistency.
- Add custom styles for the zoo component.
- Rebuild the site so changes apply.

---

### **Step 2: Add CSS**

Open your component’s CSS file and add:

CSS TBD

---

### **Step 3: Understand the Imports**

- `@import '_default/vossi/_tokens.css';`
    - Brings in design tokens (colors, spacing, typography).
- `@import '_default/components/user-account-shared.css';`
    - Adds shared styles for user account components (e.g., heading styles).

---

### **Step 4: Why These Classes Matter**

- `.user-account-zoo__animal-list`
    - Creates a responsive grid for animals.
- `.user-account-zoo__animal-item`
    - Styles each animal block with padding, border, and hover transition.

---

### **Step 5: Rebuild the Site**

Run:

```bash
npm run build:dev
```

This compiles your CSS and updates the local environment.

---

### **Checkpoint**

✅ Refresh Kiln and verify:

- Animals are displayed in a grid.
- Each animal block has padding, border, and rounded corners.
- Shared heading styles are applied.