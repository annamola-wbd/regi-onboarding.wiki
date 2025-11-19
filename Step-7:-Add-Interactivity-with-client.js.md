### **Goal**

Make your component interactive by:

*   Adding **animal emojis** next to names.
*   Showing a **sound popup** when an animal is clicked.

***

### **Step 1: What is `client.js`?**

*   Runs in the **browser**.
*   Handles **DOM manipulation** and **event listeners**.
*   Think of it as the **fun layer**—where your component comes alive.

***

### **Step 2: Your Challenge**

> Write a script that:
>
> *   Maps each animal to an emoji and sound.
> *   Updates the DOM to show emojis next to names.
> *   Adds a click handler that shows a popup with the animal’s sound.

***

### **Step 3: Hints (Write It Yourself!)**

*   Export a function that takes `el` (the component root element).
*   Create an object `animalData` with keys for each animal:
    ```js
    const animalData = {
      dog: { emoji: '🐕', sound: 'Woof!' },
      cat: { emoji: '🐱', sound: 'Meow!' },
      // ... add others
    };
    ```
*   Find all animal items:
    ```js
    const animalItems = el.querySelectorAll('.user-account-zoo__animal-item');
    ```
*   Loop through each item:
    *   Get `data-animal` attribute.
    *   Update inner HTML of `.user-account-zoo__animal-item-name` to include emoji.
    *   Add `click` event listener:
        *   Show a popup with the sound.
*   Create a helper function `showSound(item, sound)`:
    *   Append a temporary popup element.
    *   Animate it in and remove after 1.5s.

***

✅ **Checkpoint:**  
Before moving on, your component should:

*   Display emojis next to animal names.
*   Show a sound popup when you click an animal.

***

### **Step 4: Test It**

*   Refresh Kiln.
*   Click on “dog” → See 🐕 and “Woof!” popup.
*   Click on “dragon” → See 🐉 and “ROAR! 🔥” popup.

***

### **Step 5: Why This Matters**

*   Adds **delightful interactivity** for editors and users.
*   Demonstrates how client-side logic enhances static templates.

