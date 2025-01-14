We define our technical guidelines, information, and decisions here.

# Coding Conventions
- [Java Script Style Guide](https://www.w3schools.com/js/js_conventions.asp)
- [Java Script Best Practices](https://www.w3schools.com/js/js_best_practices.asp)
- [JavaScript Common Mistakes](https://www.w3schools.com/js/js_mistakes.asp)
- [JavaScript Performance](https://www.w3schools.com/js/js_performance.asp)
- We use [BEM](https://getbem.com/) for meaningful tags. [This video](https://www.youtube.com/watch?v=u-XKw585KqY) is also very helpful.
- Use self-explaining codes: meaningful class, function, and variable names.
- Only use comments to describe the reason behind your code. Not the obvious.

# Naming Conventions
- Avoid spaces in folder and file names.
- [What is camelCase, PascalCase, snake_case, and kebab-case](https://www.youtube.com/watch?v=H1lNGLBqi6o)
- Folders: `camelCase`. Example: `aboutUs`, `authPage`.
- Files: `camelCase` and `_` for further separation (instead of space). Example: `icon_team.ico`, `page_aboutUs.html`, `main.css`.

# Folder Structure
```txt
\Root
│   components.js
│   global.css
│   index.html
│   
├───assets
│   ├───fonts
│   ├───icons
│   └───images
├───components
│   ├───aboutus
│   │       componenty.html
│   │       componentz.html
│   │       
│   ├───auth
│   │   ├───singin
│   │   │       componenty.html
│   │   │       componentz.html
│   │   │
│   │   └───singup
│   │           componenty.html
│   │           componentz.html
│   │
│   ├───contactus
│   │       componenty.html
│   │       componentz.html
│   │       
│   └───shared-ui
│           layout.html
│
├───pages
│   ├───aboutus
│   │       components.js
│   │       index.html
│   │
│   ├───auth
│   │   ├───singin
│   │   │       components.js
│   │   │       index.html
│   │   │
│   │   └───singup
│   │           components.js
│   │           index.html
│   │
│   └───contactus
│           components.js
│           index.html
│
├───scripts
│   ├───aboutus
│   │       component1.js
│   │       component2.js
│   │
│   ├───auth
│   │   ├───signin
│   │   │       component1.js
│   │   │       component2.js
│   │   │
│   │   └───signup
│   │           component1.js
│   │           component2.js
│   │
│   ├───contactus
│   │       component1.js
│   │       component2.js
│   │
│   └───functions
│           sharedscripts.js
│
└───styles
    ├───aboutus
    │       component1.css
    │       component2.css
    │
    ├───animations
    ├───auth
    │   ├───signin
    │   │       component1.css
    │   │       component2.css
    │   │
    │   └───signup
    │           component1.css
    │           component2.css
    │
    └───contactus
            component1.css
            component2.css
```

### Assets
The `assets` folder includes icons, images, and fonts folders

### Components
The `components` folder contains folders, each folder contains the components of each page, and the name of the folder is determined according to the page.
-The shared-ui folder contains components that are shared between 2 or more pages

### Scripts
The `scripts` folder contains folders, each folder contains the scripts of each page , and the name of the folder is determined according to the page
The functions folder contains scripts that we can use in different pages

### Styles
The `styles` folder is like the structure of components and scripts folders, with the difference that the styles for each page are inside them, and the other difference is related to the animations folder, where we defined the animations.

### global.css
`golbal.css` We put the styles related to the whole project here

### index.html 
is landing page

### components.js
Loads landingpage components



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