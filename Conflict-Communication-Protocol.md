# Communication Protocol for Complex Merges & Conflicts

### 1. Detecting a Conflict
- If you notice a merge conflict or anticipate one:
  - Comment on the PR immediately describing the conflict.
  - Assign the PR to the original author (if not already).

### 2. Initial Resolution Attempt
- The author of the PR is responsible for attempting the first resolution.
- If they are unavailable, a teammate can step in after posting in the team channel.

### 3. Team Communication
Post a message in the team’s main channel (Whatsapp) with:
- PR link
- Short description of the conflict (files, areas affected)
- Suggested resolution if you have one

Example message:
>"Conflict in UserService.kt between PR #42 and PR #45. Both modify login(). I suggest we keep PR #45’s validation logic and merge PR #42’s error handling. Thoughts?"

### 4. Synchronous Escalation
If async discussion (chat/comments) doesn’t resolve the conflict within approx. 1 day:
Schedule a short call (~15 min) with affected developers.
If needed, one or multiple other teammates can moderate

### 5. Document the Decision
Summarize the final resolution in the PR comments. (and the wiki??)
