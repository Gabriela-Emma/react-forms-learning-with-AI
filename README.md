# React Forms Toolkit

A beginner-friendly React project demonstrating a styled contact form using **React** and **Tailwind CSS**.  
The form includes **form validation**, **API submission** (to a fake API), and responsive styling.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [System Requirements](#system-requirements)
- [Installation & Setup](#installation--setup)
- [Project Structure](#project-structure)
- [Usage](#usage)
- [AI Prompt Journal](#ai-prompt-journal)
- [Common Issues & Fixes](#common-issues--fixes)
- [References](#references)

---

## Project Overview

This project is part of a capstone to explore and document learning a new technology with AI prompts.  
It demonstrates:

- Using **React** to build interactive forms.
- Using **Tailwind CSS** for utility-first styling.
- Handling **form state** and validation with React hooks.
- Submitting form data to a fake API (`jsonplaceholder`) to simulate real backend interaction.

---

## Features

- Responsive contact form (Name, Email, Message)
- Real-time validation for required fields
- Styled with **Tailwind CSS**
- Submits data to a simulated API
- Shows success or error messages after submission
- Loading state when submitting

---

## System Requirements

- OS: Windows / Mac / Linux
- Node.js >= 18.x
- npm >= 9.x
- Editor: VS Code (recommended)
- Internet connection for API submission

---

## Installation & Setup

1. **Clone the repo** or create a project folder:

```bash
git clone <your-repo-url>
cd react-forms-toolkit
```

2. **Install dependencies:**

```bash
npm install
```

3. **Install Tailwind v4 and PostCSS:**

```bash
npm install -D @tailwindcss/postcss tailwindcss postcss autoprefixer
```

4. **Create configuration files** (if needed):

**tailwind.config.js:**

```javascript
module.exports = {
  content: ["./src/**/*.{js,jsx,ts,tsx}"],
  theme: { extend: {} },
  plugins: [],
};
```

**postcss.config.js:**

```javascript
module.exports = {
  plugins: {
    "@tailwindcss/postcss": {},
    autoprefixer: {},
  },
};
```

5. **Add Tailwind directives to `src/index.css`:**

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

body {
  @apply bg-gray-100 font-sans;
}
```

6. **Start the project:**

```bash
npm start
```

Your browser should open at `http://localhost:3000` with the form rendered.

---

## Project Structure

```
react-forms-toolkit/
├─ src/
│  ├─ App.js          # Main React component (contact form)
│  ├─ index.js        # React entry point
│  ├─ index.css       # Tailwind CSS directives
├─ public/
│  ├─ index.html      # HTML template
├─ tailwind.config.js # Tailwind configuration
├─ postcss.config.js  # PostCSS configuration
├─ package.json
└─ README.md
```
---

## Usage

1. Fill out the Name, Email, and Message fields.
2. Click Submit.
3. If fields are empty, a validation message will appear.
4. If successful, a green "Form submitted successfully!" message appears.
5. Data is sent to a fake API (https://jsonplaceholder.typicode.com/posts) to simulate a real backend.

---

---

## AI Prompt Journal

| Prompt Used | AI Response Summary | Evaluation |
|-------------|-------------------|-----------|
| "Create a React form with validation" | Generated initial form code with useState and onChange handling | Very helpful; gave base structure |
| "Add Tailwind CSS to React app" | Provided setup instructions, config, and classes for styling | Needed manual adjustment on Windows; still very helpful |
| "Simulate API submission in React form" | Added fetch POST call to jsonplaceholder with success/error handling | Excellent; made the form fully functional |
---

## Common Issues & Fixes

| Issue | Fix |
|-------|-----|
| `'tailwindcss' is not recognized` or PostCSS plugin error | Tailwind v4 uses `@tailwindcss/postcss`. Ensure `postcss.config.js` has `"@tailwindcss/postcss": {}` instead of `tailwindcss: {}`. Run `npm install -D @tailwindcss/postcss`. |
| Form not showing styles | Ensure `src/index.css` has Tailwind directives and is imported in `src/index.js`. |
| npm vulnerabilities | Run `npm audit fix` (safe) or `npm audit fix --force` (may cause breaking changes). |
---

## References

- [React Official Documentation](https://react.dev)
- [Tailwind CSS Official Documentation](https://tailwindcss.com)
- [JSONPlaceholder API](https://jsonplaceholder.typicode.com)
- Helpful blog posts and tutorials found during development.

---

## License

MIT License