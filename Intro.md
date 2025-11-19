## **Before We Begin**

Clay is an open-source CMS created by New York Media, powering sites like New York Magazine, Vulture, The Cut, Grub Street, Slate, [Radio.com](http://radio.com/), and CNN. ✨

- It’s a **WYSIWYG editor** built on Node.js.
- Core systems:
    - **Kiln**: The editing interface.
    - **Amphora**: The REST API.

📚 **Reference Links**

- Clay Intro
- Clay Product Features
- App Tour

## **Our Team’s Role**

Clay is a publishing platform for all kinds of content—homepages, section fronts, custom content—not just articles.

While **User Management** doesn’t typically handle publishing tasks day-to-day, understanding Clay’s structure is essential because our work integrates with it.

As our name suggests, we focus on **user account experiences**—things like:

- User settings
- Logging in and registering accounts
- Managing subscriptions for CNN products

This tutorial is inspired by that. We do things a little differently than other teams at CNN, so we’ve designed this guide to teach you **what you’ll actually use in your day-to-day work.**
## **Repo Structure Overview**

Here’s what matters most for us:

```
/app
  /components    → All components
  /layouts       → Page layouts
  /services      → Isomorphic services
  /styleguides   → CSS and design tokens
```

---

## **Key Concepts**

### **Pages**

- Top-level containers for content (homepage, article, video leaf, etc.).
- Define structure and point to a layout.
- Expose `/meta` endpoint for history and audit.
- How is this relevant to our team?
    - for our team, we are usually also not creating new pages often. Most of the work we do happens on pages that already exist like the settings page.
    - this is really something you can see in the repo since pages are not set there
    - **Pages are not code files** like components or layouts.
    - Instead, a page is a **data object** that:
        - References a **layout** (which defines the schema).
        - Holds **content data** for that layout.
    - Pages live in **Amphora’s database**, not in the monorepo.
    - “Think of the repo as the **blueprints** (components, layouts, templates). Pages are like **actual houses built from those blueprints**—they don’t live in the repo, they live in the database. When we bootstrap a page, we’re telling Clay to build a new house using a specific layout and components.”

### **Layouts**

- Define **data structure** for pages.
- Map schema to templates for rendering.
- How is this relevant to our team?
    - we mainly work with only a couple layouts, this is not usually something we are creating often
    - for example we have, a `user-account-settings` layout
    - A **layout** is essentially the **page template** that defines the overall HTML structure and determines where components can be placed. Think of it as the skeleton of a webpage.
        1. **Layout defines structure** → The template.hbs creates the HTML skeleton
        2. **Schema defines rules** → What components can go where and how they behave
        3. **Components fill the zones** → Actual content components (like user-account-registration, header, footer) get inserted into the zones
        4. **Bootstrap creates variants** → Different pre-configured versions for different use cases (login, registration, payment, etc.)

### **Components**

- Primary concern: **data**.
- Optional concerns: editing rules, rendering, client/server behavior, styling.
- Everything on a page is a component (article, byline, gallery, header, footer).
- How is this relevant to our team?
    - We often create an entire component that is basically an entire page
    - for example, `user-account-login` is a component that is used in the account/log-in page, and it encompasses all the elements we need on the page like the log-in form, and buttons.
    - The bootstrap file within the component or layout directory, on the other hand, is data that's used when a component or layout is first instantiated which could be during or post deployment.

good example of our work: user-account-registration

let’s open the user-account-registration folder

now let’s open the template file

there is a lot going on but let’s take a look at how we are using this component, it is great example of using components within it and it also being a component itself

**registrationForm is in the schema**

because:

- It's the main form that needs to be configured per page
- Editors need to customize form fields, text, behavior, etc.
- It's content that varies by use case

**user-account-confirmation-form is NOT in the schema**

because:

- It's a success message that appears **conditionally** after registration
- The data for it comes from the JavaScript registration flow (confirmationViewData)
- It's not meant to be edited per-page; it's controlled by the promotion configuration
- It's more of a UI state than editable content