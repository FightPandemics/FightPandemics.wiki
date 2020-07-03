## How to create a Pull Request
1. Name your branch `feature/<branchname>`, where `<branchname>` is the name you want to add (this can be whatever), if it is a change that can be tested on the build and is visible, please be sure to do so. Do not include underscores on your branch name, this will cause the branch not to be deployed on the Build URL and/or skip some checks. Name your branch i.e `feature/create-xyz-page` or `feature/fix-xyz-bug`, these are just examples, as long as you have the `feature/` on the beginning then you should be good to go. 
2. Check the files that you are committing are the only changes that you want to add. DO NOT modify the `package.json` or `package-lock.json` files, unless you are adding a new library that is needed for the service/feature. 
3. Link the proper issue / you can do this by using the right column when creating a PR or by using keywords such as `fixes`, `fixing`, `closing`, `closes` or `resolves`, if you use these words, your will be automatically linked to the issue you mention on the description. 
4. Request reviews from at least 2-4 engineers (you can request me and I will request others if you don't know who to request)
5. Link the project on the right column when you are creating the PR, so that way it will be automatically removed from our backlog.

