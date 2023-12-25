## Basic Structure

A git repo essentially has the following.

- **Working Directory**
  - The main folder where project files and changes are made.
- **.git Directory**
  - A hidden folder where Git stores metadata and the repository's history.

If it's working, this will be present. We are here to write about what's in the **Working Directory**

## Common Directories and Files

- **Source Code Directories**
  - Organized folders containing the project's source code.
- **README.md**
  - An introductory file explaining the project, often in Markdown format.
- **.gitignore**
  - Specifies the files and directories that Git should ignore.
- **LICENSE**
  - Defines the terms under which the project is licensed.
- **Documentation**
  - `/docs` or similar, containing detailed documentation of the project.
- **Tests**
  - `/tests` or similar, where test scripts and related files are stored.

## Additional Considerations

- **Configuration Files**
  - Such as `.travis.yml`, `package.json`, `pom.xml`, `docker-compose.yml`.
- **Assets and Resources**
  - Folders for images, fonts, and other resources.
- **Build or Output Directories**
  - Like `/bin`, `/build`, `/dist`, often listed in `.gitignore`.

## What we're looking for

As a simple start, we're going to check the repo for the following:
- **README.md**
- **.gitignore**
- **LICENSE**

and we'll throw a warning if we don't see 
- **Documentation**
- **Tests**