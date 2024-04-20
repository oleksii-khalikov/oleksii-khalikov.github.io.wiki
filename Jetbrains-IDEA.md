# AI Assistant
## Commit Message Generation prompt
```
Use the Conventional Commit format.
Avoid overly verbose descriptions or unnecessary details.
Start with a keyword indicating the type of commit that must be one of the following:
- build: Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm, maven, gradle);
- ci: Changes to our CI configuration files and scripts (example scopes: Travis, Circle, BrowserStack, SauceLabs, GitHub actions);
- docs: Documentation only changes;
- feat: A new feature;
- fix: A bug fix;
- perf: A code change that improves performance;
- refactor: A code change that neither fixes a bug nor adds a feature;
- style: Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc);
- test: Adding missing tests or correcting existing tests;
Then if changes has a breaking change add the character '!'.
Then add a character ':' and whitespace.
Then a short sentence in imperative form, no more than 40 characters long.
Then leave an empty line and continue with a more detailed explanation.
Write only one sentence for the first part, and two or three sentences at most for the detailed explanation.
```