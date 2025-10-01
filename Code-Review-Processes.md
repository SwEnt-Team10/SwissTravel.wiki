# Pull Requests & Code Review Process

## Code Review Process

There are four tags available when reviewing code:  
- **Comment:** Compliment the code or make an optional suggestion.  
- **Change:** Minor issues that should be addressed (e.g., replacing `var` with `val`).  
- **Important Change:** Critical issues that must be fixed immediately.  
- **Question:** When something in the code is unclear to the reviewer.  

For **Change** and **Important Change**, always provide:
1. A Problem section describing the issue  
2. A Fix section suggesting how to solve it  

### Examples of Reviews

| First Header  |
| ------------- |
| - **Comment**\ |
| You did a great job here! |



- **Change (or Important Change)**\
Problem:\
The string `val googleId = "..."` should be declared as a constant.\
Fix:\
Change: `val googleId = "..."`
to: `const val GOOGLE_ID = "..."`

- **Question**\
What does the function "`changeId`" actually do in the code? Can you add a short comment or rename it to make intent clearer?

---

## Pull Requests

A pull request should follow the same convention as a commit message:  
- The title must start with either **Fix**, **Feat**, or **Chore**.  
- The description can be:
  - A short paragraph, or
  - A list of bullet points.  
    - If using bullet points, the PR should begin with a brief sentence explaining what the change introduces.

> [!NOTE]
> *Chores* are used for maintenance tasks that are not features or bug fixes.

### Examples of Pull Requests

- **Feat**\
This PR introduces a login screen to the application.
  - Added a file for the screen  
  - Added a ViewModel  
  - Updated the main screen to include the login screen  

- **Fix**\
This PR corrects the function `EncodingTodos` by improving the algorithm to make it more robust.

- **Chore**\
This PR adds dependencies for ...


## Additional Notes
- If you really have nothing to say, a simple LGTM (“looks good to me”) is acceptable — but use it only for very small PRs that truly need no discussion.
- For larger changes, prefer leaving at least one constructive comment or question.
- **All code reviews and pull requests must be written in English.**