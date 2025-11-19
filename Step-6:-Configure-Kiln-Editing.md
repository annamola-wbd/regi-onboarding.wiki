### **Goal**

Improve the editing experience in Kiln by:

*   Linking your schema fields to Kiln inputs.
*   Adding a **form validation rule** that warns editors if they select “dragon.”

***

### **Step 1: What is `kiln.js`?**

*   Kiln uses this file to:
    *   Define **custom editing behavior** for your component.
    *   Add **validation logic** when saving.
*   Think of it as the **UX layer for editors**.

***

### **Step 2: Your Challenge**

> Write a Kiln configuration that:
>
> *   Creates a Kiln input for `animalList`.
> *   Adds a validation rule:
>     *   If “dragon” is selected, show a warning message.
>     *   Do **not block saving** (just warn).

***

### **Step 3: Hints (Write It Yourself!)**

*   Start by importing `KilnInput` from `window.kiln.kilnInput`.
*   Export a function that takes `schema` as a parameter.
*   Create a `kilnSchema` instance for the whole schema.
*   Create a Kiln input for `animalList`:
    ```js
    schema.animalList = new KilnInput(schema, 'animalList');
    ```
*   Add `schema.formValidation`:
    *   Get `animalList` value.
    *   If it includes `"dragon"`, show a warning using `kilnSchema.showSnackBar({ message, position: 'center' })`.
    *   Return `true` so saving is allowed.

***

✅ **Checkpoint:**  
Before moving on, your file should:

*   Warn editors when “dragon” is selected.
*   Allow saving even if the warning appears.

***

### **Step 4: Test It**

*   Go to Kiln.
*   Add “dragon” to your animal list.
*   Save the page:
    *   ✅ You should see a **warning snackbar**:  
        *“⚠️ Warning: Dragons require special fire-proof enclosures!”*
    *   ✅ The save should succeed.

***

### **Step 5: Why This Matters**

*   Kiln validation improves **editor experience**.
*   Warnings help prevent mistakes without blocking workflow.

