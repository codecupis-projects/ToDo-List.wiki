We define our technical guidelines, information, and decisions here.

# Coding Conventions
- [Java Script Style Guide](https://www.w3schools.com/js/js_conventions.asp)
- [Java Script Best Practices](https://www.w3schools.com/js/js_best_practices.asp)
- [JavaScript Common Mistakes](https://www.w3schools.com/js/js_mistakes.asp)
- [JavaScript Performance](https://www.w3schools.com/js/js_performance.asp)
- We use [BEM](https://getbem.com/) for meaningful tags. [This video](https://www.youtube.com/watch?v=u-XKw585KqY) is also very helpful.
- Use self-explaining codes: meaningful class, function, and variable names.
- Only use comments to describe the reason behind your code. Not the obvious.

# Folder Structure
```
root
├── assets # Include art files like fonts, images, etc
├── components
├── pages
├── scripts
├── styles
├── components.js
├── global.css
└── index.html
```

# Technology Stack
Frameworks, tools, and technologies we use for our project:
- Pure HTML, CSS, and JavaScript.
- Git and GitHub for version control.

# Git Conventions
- [Learn Git Flow](https://www.youtube.com/watch?v=Aa8RpP0sf-Y)
  ![Git Flow Diagram](https://www.gitkraken.com/wp-content/uploads/2021/03/git-flow-4.svg)
- We use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) for commit messages.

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
[Workflow](https://docs.google.com/presentation/d/1Jsr80_rRkYyhtNWCgR8NIih83uzBCRso55l--2O34Io/edit#slide=id.g32270a3bcc4_0_0)
- Developer is assigned a task.
- Developer starts task
  - Moves the task from ToDO to Doing.
  - Creates a feature branch of the develop branch with the `developerName-taskName` name.
- Developer finishes the task
  - Moves the task from Doing to Done.
  - Creates a pull request in the GitHub.
- Tech Lead reviews the task
  - If it's OK
    - Moves the task from Done to Accepted.
    - Accepts pull request: Merges the feature branch with the develop branch.
  - If it's not OK
    - Moves the task from Done to Rejected.
    - Tells the developer the issues to fix: With comments on the task, pull request, telegram, or on meets.
    - Developer can start fixing the issues
      - Moves the task from Rejected to Doing.
      - Continues working on the feature branch.