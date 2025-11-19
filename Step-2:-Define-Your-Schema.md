### **Goal**

Create a `schema.yml` file for the **User Account Zoo** component. This schema will allow editors to select multiple animals from a predefined list when configuring the component in Kiln.

---

### **Step 1: What is a Schema?**

The `schema.yml` file defines:

- **Fields** your component uses.
- How those fields appear in the **Kiln editor** (input type, labels, help text).
- Any **options** for dropdowns or selectors.

Think of it as the **blueprint for your component’s data**.

---

### **Step 2: Your Challenge**

> Build a schema that:
> 
> - Has a description: “The user account zoo”
> - Includes one field: `animalList`
> - Lets editors select **multiple animals** from a dropdown
> - Provides options: `dog, cat, bird, dragon, fish, horse`

---

### **Step 3: Start Writing**

Here’s how to approach it (don’t copy-paste yet—write it yourself!):

- **Hint 1:** Begin with updating the `_description` at the top.
- **Hint 2:** Define `animalList` with `_label` and `_has`.
- **Hint 3:** Use `input: select` and `multiple: true` for multi-select.
- **Hint 4:** Add `options` as an array of objects with `name` and `value`.
- **Hint 5:** Group the field under `_groups` → `settings`.

---

### **Step 4: Check Your Work**

Once you’ve written your schema, compare it to the expected version:

<details>
  <summary>Click here to reveal the expected code</summary>
  
  ```yaml
_description: |
  The user account zoo

animalList:
  _label: Animal List
  _has:
    input: select
    help: List of animals to display in the zoo.
    noneOption: false
    multiple: true
    options:
      - name: dog
        value: dog
      - name: cat
        value: cat
      - name: bird
        value: bird
      - name: dragon
        value: dragon
      - name: fish
        value: fish
      - name: horse
        value: horse

_groups:
  settings:
    fields:
      - animalList
```
  
</details>


---

### **Step 5: Why Each Part Matters**

- `_description`: Helps editors understand the component.
- `animalList`: Field name used in templates and model.
- `_has`: Defines input type and behavior in Kiln.
- `options`: Predefined choices for editors.
- `_groups`: Organizes fields in Kiln UI.

---

### **Checkpoint**

✅ Open Kiln and verify:

- You see a **multi-select dropdown** labeled “Animal List.”
- Options include dog, cat, bird, dragon, fish, horse.