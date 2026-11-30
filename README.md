# Designers

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active%20Development-orange?style=flat-square)

> A static front-end web project built with HTML5 and CSS3, focused on website structure, interface design, and front-end development fundamentals.

---

## 01. Overview

**Designers** is a front-end web development project built using HTML5 and CSS3. The repository contains three primary web pages: a homepage, a login interface, and a registration interface.

The project uses a centralized CSS stylesheet for visual presentation and locally stored image assets for interface elements.

It is currently under active development, with an emphasis on improving front-end structure, styling consistency, maintainability, and overall user interface design.

### Project Scope

The current implementation focuses exclusively on static front-end development.

- No backend integration.
- No database connectivity.
- No functional authentication system.
- No JavaScript-based application logic.
- No framework or build system.

The repository serves as an evolving foundation for future front-end functionality and improvements.

### Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and content |
| CSS3 | Layout and visual styling |
| Git | Version control |
| GitHub | Source code hosting |
| Visual Studio Code | Development environment |

**Current implementation:** HTML5 + CSS3.

---

## 02. Codebase Breakdown

### Repository Structure

```text
Designers/
│
├── .gitignore
│
├── Login.html
├── homepage.html
├── register.html
│
├── icon.jpeg
├── welcome.png
│
└── style.css
```

### File Responsibilities

| File | Responsibility | Notes / Dependencies |
|---|---|---|
| `.gitignore` | Git exclusion configuration | Defines files and directories Git should ignore |
| `Login.html` | Login interface | Contains login page markup and form elements |
| `homepage.html` | Main website interface and entry point | Uses the shared stylesheet and relevant visual assets |
| `register.html` | Registration interface | Contains registration page markup and form elements |
| `icon.jpeg` | Supporting image asset | Used for visual identification or interface decoration |
| `welcome.png` | Welcome or introductory visual asset | Referenced using a relative file path |
| `style.css` | Central styling resource | Handles visual presentation across HTML pages |

### Architecture Overview

The project follows a simple static-site architecture.

HTML documents define the individual page structures, while the shared stylesheet manages their visual presentation.

```text
                 HTML PAGES
                     |
          +----------+----------+
          |          |          |
       Homepage    Login    Registration
          |          |          |
          +----------+----------+
                     |
                  style.css
                     |
                Image Assets
                 /       \
             icon.jpeg  welcome.png
```

This structure keeps content and styling separate, making the codebase easier to understand and maintain.

### Page Navigation

The three HTML files represent separate page entry points:

- `homepage.html` – Main website interface.
- `Login.html` – Login interface.
- `register.html` – Registration interface.

Navigation between these pages should be handled through HTML links where implemented.

---

## 03. Local Development Workflow

The project does not currently require a package manager, compilation process, or framework-specific setup.

A modern browser and a code editor are sufficient to work with the current implementation.

### Prerequisites

- Git installed on your system.
- Visual Studio Code (recommended).
- A modern web browser.
- Live Server extension (optional).

### 3.1 Clone the Repository

```bash
git clone https://github.com/arshchadha/Designers.git
```

### 3.2 Navigate to the Project

```bash
cd Designers
```

### 3.3 Open the Codebase

Launch the project in Visual Studio Code:

```bash
code .
```

Alternatively, open the repository folder manually through VS Code.

### 3.4 Inspect the Repository

Display the project files:

```bash
ls -la
```

Check the current Git working tree:

```bash
git status
```

List tracked repository files:

```bash
git ls-files
```

### 3.5 Run Locally

**Option A: Direct Browser Execution**

1. Navigate to the project directory.
2. Locate `homepage.html`.
3. Open it in your preferred browser.
4. Open the other HTML files individually when required.

**Option B: VS Code Live Server**

1. Open the project in Visual Studio Code.
2. Install the Live Server extension.
3. Open `homepage.html`.
4. Right-click inside the editor.
5. Select `Open with Live Server`.

**Option C: Python HTTP Server**

If Python 3 is installed, execute:

```bash
python3 -m http.server 8000
```

Open the following address in your browser:

```text
http://localhost:8000/homepage.html
```

Stop the server using `Ctrl + C`.

### Development Workflow

```text
       Clone Repository
              |
        Inspect Files
              |
       Modify HTML / CSS
              |
         Save Changes
              |
       Test in Browser
              |
       Review Git Status
              |
       Commit Changes
              |
       Push to GitHub
```

No build or compilation step is currently required.

---

## 04. Design & Code Conventions

The repository currently uses a straightforward separation between HTML structure and CSS presentation.

The following conventions are recommended for maintaining consistency as the codebase grows. They are proposed standards rather than claims about every existing file.

### 4.1 HTML Structure

Recommended practices:

- Use the HTML5 document declaration.
- Maintain consistent indentation.
- Use semantic HTML elements where appropriate.
- Keep page-specific content in its respective HTML document.
- Use descriptive class and ID names.
- Provide meaningful alternative text for informative images.
- Associate form labels with their corresponding inputs.
- Maintain consistent document structure across pages.

Recommended HTML5 document structure:

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">

    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <title>Designers</title>

    <link rel="stylesheet" href="style.css">
</head>

<body>

    <main>
        <!-- Page content -->
    </main>

</body>
</html>
```

### 4.2 CSS Organization

`style.css` acts as the central styling resource.

As the stylesheet grows, organizing CSS rules into logical sections will improve readability and maintainability.

Suggested organization:

```css
/* =========================
   Global Styles
========================= */

/* =========================
   Typography
========================= */

/* =========================
   Layout
========================= */

/* =========================
   Navigation
========================= */

/* =========================
   Forms
========================= */

/* =========================
   Buttons
========================= */

/* =========================
   Responsive Styles
========================= */
```

### 4.3 Naming Conventions

Recommended naming practices:

| Element | Convention | Example |
|---|---|---|
| HTML files | Descriptive names | `homepage.html` |
| CSS classes | Lowercase, hyphen-separated | `.login-container` |
| CSS IDs | Descriptive identifiers | `#register-form` |
| Image assets | Descriptive filenames | `welcome.png` |
| CSS variables | Lowercase with hyphens | `--primary-color` |

Consistent naming helps prevent confusion and makes future modifications easier.

### 4.4 Asset Management

The current repository stores image assets in its root directory.

As the project expands, moving visual resources into dedicated directories would provide a cleaner structure.

Suggested future organization:

```text
Designers/
│
├── assets/
│   ├── images/
│   │   ├── welcome.png
│   │   └── icon.jpeg
│   │
│   └── icons/
│
├── css/
│   └── style.css
│
├── Login.html
├── homepage.html
├── register.html
│
└── .gitignore
```

If files are reorganized, all corresponding HTML and CSS asset references must be updated.

### 4.5 Maintainability & Refactoring

Potential improvements as development progresses:

- Consolidate repeated CSS declarations.
- Introduce CSS custom properties for shared colors and spacing.
- Avoid unnecessarily specific selectors.
- Reduce duplicated HTML markup.
- Separate page-specific styles when required.
- Establish reusable interface components.
- Maintain consistent asset paths.
- Review browser console errors during testing.

The objective is to maintain readable and predictable code without introducing unnecessary architectural complexity.

---

## 05. Preview

A visual preview helps developers understand the interface without having to clone the repository.

A homepage screenshot can be added here once captured.

**Suggested screenshot location:**

```text
screenshots/
└── homepage-preview.png
```

After adding the actual screenshot, insert:

```markdown
![Designers Homepage](screenshots/homepage-preview.png)
```

The screenshot should represent the actual current implementation, not a mockup or concept design.

---

## 06. Development Checklist & Future Improvements

The following checklist outlines potential improvements and future development milestones.

These are planned tasks, not necessarily existing bugs.

### Front-End Structure

- [ ] Review HTML structure across all three pages.
- [ ] Improve semantic HTML5 usage.
- [ ] Standardize class and ID naming.
- [ ] Remove redundant markup where necessary.
- [ ] Improve consistency across homepage, login, and registration interfaces.

### CSS & Responsive Design

- [ ] Review and consolidate duplicate CSS rules.
- [ ] Introduce reusable CSS custom properties.
- [ ] Implement mobile, tablet, and desktop breakpoints.
- [ ] Test layouts across different viewport sizes.
- [ ] Improve image sizing and rendering.
- [ ] Standardize typography and spacing.

### Form Functionality

- [ ] Introduce JavaScript for client-side interactions.
- [ ] Implement login form validation.
- [ ] Implement registration form validation.
- [ ] Add appropriate error and success messages.
- [ ] Handle invalid and incomplete form submissions.

### Architecture & Optimization

- [ ] Organize assets into dedicated directories.
- [ ] Consider separating shared and page-specific styles.
- [ ] Optimize image file sizes.
- [ ] Improve accessibility.
- [ ] Test cross-browser compatibility.
- [ ] Review Git tracking and `.gitignore` configuration.

### Future Development

- [ ] Explore backend integration.
- [ ] Implement secure user authentication.
- [ ] Introduce persistent data handling.
- [ ] Perform functional testing.
- [ ] Improve overall performance and maintainability.

**Technical note:** The current login and registration pages are front-end interfaces. Actual authentication, credential verification, database connectivity, and server-side validation require additional development.

---

## 07. Version Control

Git is used to track source code changes and maintain the repository's development history.

### Common Git Commands

Check repository status:

```bash
git status
```

Stage modified files:

```bash
git add .
```

Commit changes:

```bash
git commit -m "Update: improve front-end structure"
```

Push changes to GitHub:

```bash
git push origin main
```

Review commit history:

```bash
git log --oneline
```

### Feature Branch Workflow

For isolated development work, create a separate branch:

```bash
git checkout -b feature/new-feature
```

After completing the changes, commit and push the branch:

```bash
git add .
git commit -m "Add: new feature"
git push -u origin feature/new-feature
```

This approach helps keep development changes organized and supports future collaboration.

---

## 08. Author

**Arshchadha**

Front-End Development | HTML5 | CSS3 | Programming

GitHub: [@arshchadha](https://github.com/arshchadha)

---

## 09. Project Status

| Attribute | Current Status |
|---|---|
| Development Stage | Active Development |
| Primary Technologies | HTML5, CSS3 |
| Architecture | Static Front-End |
| Build System | Not Required |
| JavaScript | Not Currently Implemented |
| Backend | Not Implemented |
| Database | Not Implemented |
| Authentication | Not Implemented |

---

*Designers — An evolving front-end development project built through hands-on coding, experimentation, and continuous improvement.*
