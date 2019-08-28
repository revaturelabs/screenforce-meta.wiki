## Gitflow

Each repository in screenforce-meta has `master`, `staging`, and `dev` branches which are managed by the product owner and operations team. The `sledgehammer`branch belongs to the product owner and should not be touched.

During your iteration, branches should be created off of dev in all repositories. Branch names should follow the convention `feature-{issue number}`, with the issue number corresponding to an issue in the Screenforce project in this screenforce-meta repo.

Pull requests from feature branches to the dev branch are required for your code's inclusion in the Screenforce codebase. Your trainer or the product owner will review these PRs and approve or request changes.

## Code Quality and Style

### Travis CI builds

### Test coverage

### YML
The convention for .yml files:
- The document begins with the Spring declaration with no white space
- All other main lines of the YML file begin with no white space 
- From this initial main line, all following lines will get four additional white spaces
- This process continues for as many additional lines as needed, with each getting an additional four white spaces
- If any comments are added to the YML file then the # should be at the third white space
- Any information for the comment should follow the line spacing listed above, so the # can be removed but the convention remains the same

## Documentation

## Issue and Feature Tracking
  
## UI/UX  
  
### Style Guide  
  
![ScreenForce Style Guide](https://raw.githubusercontent.com/revaturelabs/screenforce-meta/master/assets/ScreenForceStyleGuide.jpg)  
  
>To edit this style guide, please use the ScreenForceStyleGuide.xlsx file found [here](https://github.com/revaturelabs/screenforce-meta/tree/master/assets).