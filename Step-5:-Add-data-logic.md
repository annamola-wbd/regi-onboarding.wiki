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

✅ **Checkpoint:**

Before moving on, your file should:

- Add `totalCount` during render.
- Validate at least one animal during save.