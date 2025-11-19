### **Goal**

Create a `template.hbs` file that:

- Displays the **CNN Zoo heading**.
- Loops through the `animalList` from your schema.
- Renders each animal inside a styled container.

---

### **Step 1: What is `template.hbs`?**

- This file defines **how your component’s data is rendered in HTML**.
- It uses **Handlebars syntax** (`{{ }}`) to insert dynamic data.
- Kiln and Amphora use this template when rendering the component on a page.

---

### **Step 2: Your Challenge**

> Build a template that:
> 
> - Wraps the component in a container.
> - Displays a heading: “CNN Zoo”.
> - Loops through `animalList` and renders each animal name inside a styled block.

---

### **Step 3: Scaffold the Structure**

Here’s the expected structure (you can copy this, but read the explanations carefully):

```html
<div data-uri="{{default _ref _self}}" class="{{componentVariation}}">
    <div class="user-account-shared__wrapper">
        <div class="user-account-shared__heading">CNN Zoo</div>
        <div class="user-account-zoo__animal-list">
            {{#each animalList as |animal|}}
                <div class="user-account-zoo__animal-item" data-animal="{{animal}}">
                    <div class="user-account-zoo__animal-item-name">{{animal}}</div>
                </div>
            {{/each}}
        </div>
    </div>

```

---

### **Step 4: Understand the Pieces**

[Handlebars Online Reference Guide](https://handlebarsjs.com/guide/)

- **`data-uri="{{default _ref _self}}"`**
    - Ensures the component references its own URI for Amphora.
- **`class="{{componentVariation}}"`**
    - Allows variation classes for styling (e.g., different themes).
- **`user-account-shared__wrapper`**
    - Shared wrapper class for consistent layout across user account components.
- **`user-account-shared__heading`**
    - Heading style used across user account components.
- **`user-account-zoo__animal-list`**
    - Container for all animals.
- **`{{#each animalList as |animal|}}`**
    - Loops through the `animalList` array from your schema.
- **`data-animal="{{animal}}"`**
    - Adds a data attribute for potential JS behavior.
- **`user-account-zoo__animal-item-name`**
    - Displays the animal name.

---

### **Step 5: Why Class Names Matter**

- We use **BEM-style naming**:
    - `block__element--modifier`
- This keeps styles **predictable and scoped**.
- Example:
    - `user-account-zoo__animal-item` = element inside the zoo block.
    - `user-account-shared__heading` = shared heading style across components.

---

### **✅ Checkpoint**

Add your template and refresh the page:

- You should see **CNN Zoo** as a heading.
- Each selected animal should appear. 
- We shouldn't be seeing any refined styling, that we'll cover that in an upcoming next step.