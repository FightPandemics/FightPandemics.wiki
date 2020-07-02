## How to create a Pull Request
1. Make sure your branch name is named `feature/<branchname>` if it is a change that can be tested on the build and is visible. Do not include underscores on your branch name, this will cause the branch not to be deployed on the Build URL and/or skip some checks. 
2. Make sure that the files that you are committing are the only changes that you want to add. DO NOT modify the `package.json` or `package-lock.json` files, unless you are adding a new library that is needed for the service / feature. 
3. Make sure you have linked the proper issue / you can do this by using the right column when creating a PR or by using keywords such as `closing` `this pr closes` or `resolves`, if you use these words, your will be automatically linked to the issue you mention on the description. 
4. Make sure you request reviews from at least 2-4 engineers (you can request me and I will request others if you don't know who to request)
