## **Hands-On Challenge: Build the CNN User Account Zoo 🦁**

Big news: CNN users want a zoo! Your mission is to create a component that lets them add animals to their zoo.

add instructions for their local environment

### **Step 1: Scaffold the Component**

Run the generator script:

(make sure you run this in `cnn-content-hub/app`)

`npm run create-component`

Show more lines

You’ll be prompted for:

- **Component name**: `user-account-zoo`
- **Type**: `basic`
- **Files to include**:
    - ✅ `model.js`
    - ✅ `kiln.js`
    - ✅ `client.js`
- **Include hbs test file?**: `y`
- **Bootstrap site**: `cnn`
- **Bootstrap type**: `seed`

    Seeds - pages and components that we create and don’t ever expect expect to recreate again. This is only ever run once on an environment. These are tied to actual instances and are not bootstraps.
    
    Templates - essentially bootstrap instances of components, pages, layouts. These run on every deployment. Bootstraps are not meant to hold state
    

✅ When complete, you’ll have a folder with:

```
*app/components/user-account-zoo
  /bootstrap.yml           → Initial seed data
  /client.js               → Client-side behavior logic
  /kiln.js                 → Kiln editing configuration
  /model.js                → Server-side data logic
  /schema.yml              → Data structure definition
  /template.hbs            → HTML rendering template
*app/styleguides/_default/components         
  /user-account-zoo.css    → Component-specific styles
*app/test/components/user-account-zoo    
  /client.js               → Tests client behavior
  /kiln.js                 → Tests Kiln config
  /model.js                → Tests data logic
  /template.test.js        → Tests template rendering
*content-bootstraps/sites/cnn/components/seed
  /user-account-zoo.yml    → Bootstrap seed data
```