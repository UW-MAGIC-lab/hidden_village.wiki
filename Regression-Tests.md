# Links to different regression tests
Regression tests, in lieu of automated tests, are going to be a first step for us to give security that the software is working. 

Below are links for each major feature:
- SignIn Screen: https://github.com/UW-MAGIC-lab/hidden_village/wiki/Regression-Test:-SignIn-Screen
- Face Mesh: https://github.com/UW-MAGIC-lab/hidden_village/wiki/Regression-Test:-Face-Mesh
- Database Write Functionality: https://github.com/UW-MAGIC-lab/hidden_village/wiki/Regression-Test:-Database-Write-Functionality

Information that is covered by these links should include:
- description of the feature
- feature's author(s) name(s)
- date feature was added
- step-by-step instructions for how to replicate a "happy path", which should follow the three A's of testing:
  - **Arrange** (what do I need to change/what state needs to be added in order to test this feature)
  - **Act** (what action is taken by a user to use this feature)
  - **Assert** (what should a user expect after the action the user took was successful)
- If major bugs/edge cases have been discovered, a list of edge cases that have been encountered, including:
  - when the edge case was addressed
  - what the edge case was
  - steps to replicate the edge case (see three A's of testing above)