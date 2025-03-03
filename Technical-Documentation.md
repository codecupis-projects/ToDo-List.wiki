We define our technical guidelines, information, and decisions here.

# Coding Conventions
- [Java Script Style Guide](https://www.w3schools.com/js/js_conventions.asp)
- [Java Script Best Practices](https://www.w3schools.com/js/js_best_practices.asp)
- [JavaScript Common Mistakes](https://www.w3schools.com/js/js_mistakes.asp)
- [JavaScript Performance](https://www.w3schools.com/js/js_performance.asp)
- We use [BEM](https://getbem.com/) for meaningful tags. [This video](https://www.youtube.com/watch?v=u-XKw585KqY) is also very helpful.
- Use `kebab-case` for HTML tag ids. Example: `main-container`, `user-profile`.
- Use self-explaining codes: meaningful class, function, and variable names.
- Only use comments to describe the reason behind your code. Not the obvious.

# Folder & File Naming Conventions
- Only letters, numbers & dashes.
- `kebab-case`. Example: `assets`, `pages`, `about-us`, `main.css`, `icon-team.ico`, `about-us.html`.
- [More Info](https://learntheweb.courses/topics/naming-conventions/)

# Folder Structure

## Root
Structure of the website.
- `custom-elements.json`: Information of custom HTML tags (we defined in the `components` folder) to be shown/detected by the `visual studio code` editor.
- `index.html`: Website's start page.
- `README.md`: Project information.
- Other folders are explained in the next sections.
``` txt
root
├── assets
├── components
├── pages
├── scripts
├── styles
├── custom-elements.json
├── index.html
└── README.md
```

## Assets
Shared art files
```txt
assets
├── fonts
├── icons
└── images
```

## Components
Reusable parts of the website as [web components](https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://www.youtube.com/watch%3Fv%3D2I7uX8m0Ta0%26pp%3DygUQI2NvbXBvbmVudG1ha2luZw%253D%253D&ved=2ahUKEwiF28T71O6LAxVjh_0HHSf0BZkQwqsBegQIQxAF&usg=AOvVaw0B35A0ivJ7hcvfEQ2CMuMh).

You can duplicate the `template` folder as a starting point to create your component.
```txt
components
├── template
├── component1
├── component2
└── ...
```

### A Component
Structure of a component folder.
- `component.js`: The core of our component. Connects the HTML, CSS, and JS together and define it as a custom HTML tag.
- `styles.css`: Styles of this component. Only applied to this component.
- `template.html`: HTML structure of this component.
- `test`: Put your tests here. For example, the `page.html` contains `<my-component>` tag in a page to test it.
```txt
my-component
├── src
│   ├── component.js
│   ├── styles.css
│   └── template.html
└── tests
    └── page.html   
```

## Pages
Root pages of the website with their unique URLs.

You can duplicate the `template` folder as a starting point to create your component.
```txt
pages
├─── template
├─── page1
├─── page2
└─── ...
```

### A Page
Structure of a page folder.
- `index.html`: Page's HTML structure.
- `script.js`: Page's Javascript codes. (Optional)
- `styles.css`: Page's styles. (Optional)
```txt
my-page
├── index.html 
├── script.js
└── styles.css
```

## Scripts
Shared scripts on the website.
- `components.js`: Utility codes to help define components of the website.
```txt
scripts
├── components.js
└── ...
```

## Styles
Shared styles on the website.
- `global.css`: Shared styles for the entire website.
- `rest.css`: Resets the style to the default values. It's also included in the `global.css`.
```txt
scripts
├── global.css
├── reset.css
└── ...
```

# Technology Stack
Frameworks, tools, and technologies we use for our project:
- Pure HTML, CSS, and JavaScript.
- Git and GitHub for version control.

# Git Conventions
- [Learn Git Flow](https://www.youtube.com/watch?v=Aa8RpP0sf-Y)
  ![Git Flow Diagram](https://www.gitkraken.com/wp-content/uploads/2021/03/git-flow-4.svg)
- Similar to [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), we write our commit messages like so:
  - Add/Change something: `feat: message`. Example: `feat: add footer to the landing page`
  - Fix something: `fix: message`. Example: `fix: fix authentication issue in the sign-in function`

# Testing
Test cases and tools... will be completed

# Deployment & Infrastructure 
How to build and deploy our website...
For now, we build and deploy manually.
In the future, we can learn and use GitHub's CI/CD for automatic processes.

# Semantic Versioning
For versioning of our products, we use [Semantic Versioning](https://semver.org/).
In simple terms, our product versions will be `MAJOR.MINOR.PATCH` like `0.1.0` or `1.4.2`.
- `MAJOR` version when you make incompatible API changes.
- `MINOR` version when you add functionality in a backward compatible manner.
- `PATCH` version when you make backward compatible bug fixes.

# Development Workflow
- [Workflow Diagram](https://docs.google.com/presentation/d/1Jsr80_rRkYyhtNWCgR8NIih83uzBCRso55l--2O34Io/edit#slide=id.g32270a3bcc4_0_0)
- [Workflow Actions](https://docs.google.com/presentation/d/1Jsr80_rRkYyhtNWCgR8NIih83uzBCRso55l--2O34Io/edit#slide=id.g32270a3bcc4_0_27)