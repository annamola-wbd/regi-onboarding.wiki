### **Goal**

Enhance your component by:

- Adding **computed data** (total animal count).
- Validating input when saving.
- Updating the template to display the total count.

---

### **Step 1: What is `model.js`?**

- Runs on the **server side**.
- Two main functions:
    - `render`: Runs every time the page loads. Adds computed data.
    - `save`: Runs when the editor saves changes. Validates data.

Think of it as the **brains of your component**—it ensures data integrity and adds useful computed values.

---

### **Step 2: Your Challenge**

> Write two functions:
> 
> - `render`: Add `totalCount` based on `animalList.length`.
> - `save`: Throw an error if `animalList` is empty.

---

### **Step 3: Hints (Write It Yourself!)**

- Start with

```jsx
module.exports.render = (_uri, data) => {

};

module.exports.save = (_uri, data) => {

};
```

- Pull `animalList` from `data` using destructuring.
- Compute `totalCount` and add it to `data`.
- Return `data`.

For `save`:

- Same destructuring.
- If `animalList.length === 0`, throw an error.
- Return `data`.

---

### **Step 4: Check Your Work**

Once you’ve written your code, compare it to the expected version:

<details>
  <summary>Click here to reveal the expected code</summary>
  
  ```js
// RENDER: Adds computed data (runs every page load)
module.exports.render = (_uri, data) => {
  const { animalList = [] } = data;

  // Add the total count - this is computed, not stored
  data.totalCount = animalList.length;

  return data;
};

// SAVE: Validates data (runs when editor saves in CMS)
module.exports.save = (_uri, data) => {
  const { animalList = [] } = data;

  // Validation: Must have at least 1 animal
  if (animalList.length === 0) {
    throw new Error('You must select at least one animal!');
  }

  return data;
};

```
  
</details>

---

## ✅ **Checkpoint:**

Before moving on, your file should:

- Add `totalCount` during render.
- Validate at least one animal during save.

### **Step 4: Update Your Template**

Now display the total count. Add this block **above the animal list**:

```html
<div class="user-account-zoo__count">
	Total Animals: <strong>{{totalCount}}</strong>
</div>
```

---

### **Step 5: Why This Matters**

- `render` adds **computed data** without storing it in Amphora.
- `save` ensures **data integrity** before saving.
- Template update makes the component **more informative** for users.

---

### **Checkpoint**

✅ Refresh Kiln:

- Select animals → See **Total Animals: X** update.
- Try saving with no animals → See validation error.