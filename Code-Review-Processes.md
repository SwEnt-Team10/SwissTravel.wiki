# Pull Request
A pull request should follow the same convention as a commit message: the title must start with either Fix, Feat or Chores.

The description can be written as a short paragraph or as a list of bullet points.
If you choose bullet points, the PR should begin with a brief sentence explaining what the change introduces.
Chores are used for maintenance tasks that are not features or bug fixes.

### Examples of pull requests
```markdown
Feat
This PR introduces a login screen to the application.
Added a file for the screen
Added a ViewModel
Updated the main screen to include the login screen
```

>Fix
>This PR corrects the function EncodingTodos by improving the algorithm to make it more robust.

Chores
This PR adds dependecies for ...

Code Review Process
There are four tags available when reviewing code: Comment, Change, Important Change, and Question.

Comment → Use this to compliment the code or make an optional suggestion.
Change → Use this for minor issues that should be addressed (e.g., replacing var with val).
Important Change → Use this for critical issues that must be fixed immediately.
Question → Use this when something in the code is unclear to the reviewer.

For Change and Important Change, always provide:
A Problem section describing the issue
A Fix section suggesting how to solve it