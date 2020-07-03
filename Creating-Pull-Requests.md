## How to create a Pull Request
1. Name your branch `feature/<branchname>`, where `<branchname>` is the name you want to add (this can be whatever), if it is a change that can be tested on the build and is visible, please be sure to do so. Do not include underscores on your branch name, this will cause the branch not to be deployed on the Build URL and/or skip some checks. Name your branch i.e `feature/create-xyz-page` or `feature/fix-xyz-bug`, these are just examples, as long as you have the `feature/` on the beginning then you should be good to go. 
2. Check the files that you are committing are the only changes that you want to add. DO NOT modify the `package.json` or `package-lock.json` files, unless you are adding a new library that is needed for the service/feature. 
3. Link the proper issue / you can do this by using the right column when creating a PR or by using keywords such as `fixes`, `fixing`, `closing`, `closes` or `resolves`, if you use these words, your will be automatically linked to the issue you mention on the description. 
4. Request reviews from at least 2-4 engineers (you can request me and I will request others if you don't know who to request)
5. Link the project on the right column when you are creating the PR, so that way it will be automatically removed from our backlog.

### 1. Push your local feature/branch to GitHub

- Name your branch `feature/<branchname>`, where `<branchname>` is the name you want to add (this can be whatever), if it is a change that can be tested on the build and is visible, please be sure to do so. Do not include underscores on your branch name, this will cause the branch not to be deployed on the Build URL and/or skip some checks. Name your branch i.e `feature/create-xyz-page` or `feature/fix-xyz-bug`, these are just examples, as long as you have the `feature/` on the beginning and no underscores then you should be good to go.
- Check the files that you are committing are the only changes that you want to add. DO NOT modify the `package.json` or `package-lock.json` files, unless you are adding a new library that is needed for the service/feature.

    `git push --set-upstream origin feature/<BRANCH-NAME-HERE>`

- Make sure the format of your branch is `feature/<BRANCH-NAME-HERE>`
    - If it's not, on the same branch, run `git checkout -b feature/<BRANCH-NAME-HERE>`
    - Then push it to GitHub with the first command above

### 2. Go to the repo, you should see your push in the "Pull requests" tab, then click "Compare & pull request"

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8925ebe7-fc78-48d2-9f8f-73107baf517a/Screen_Shot_2020-04-30_at_4.20.24_PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8925ebe7-fc78-48d2-9f8f-73107baf517a/Screen_Shot_2020-04-30_at_4.20.24_PM.png)

### 3. Add a meaningful title and follow the instructions in the text body

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/43594061-5be0-4669-8379-9d50d2b29db7/Screen_Shot_2020-04-30_at_4.22.34_PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/43594061-5be0-4669-8379-9d50d2b29db7/Screen_Shot_2020-04-30_at_4.22.34_PM.png)

### 4.  Link it to the respective issue

- Link the proper issue / you can do this by using the right column when creating a PR or by using keywords such as `fixes`, `fixing`, `closing`, `closes`, or `resolves`, if you use these words, it will be automatically linked to the issue you mention on the description.
- For more info refer to the [official instructions from Github](https://help.github.com/en/github/managing-your-work-on-github/linking-a-pull-request-to-an-issue)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/9f61cd08-96af-45a1-898a-301005b684f8/Screen_Shot_2020-04-30_at_4.26.45_PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/9f61cd08-96af-45a1-898a-301005b684f8/Screen_Shot_2020-04-30_at_4.26.45_PM.png)

### 5. Scroll down to review your changes, and make sure the files and changes are the only things that are being committed

- Check the files that you are committing are the only changes that you want to add. DO NOT modify the `package.json` or `package-lock.json` files, unless you are adding a new library that is needed for the service/feature.

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/45c80781-537b-4111-9090-0494fd618707/Screen_Shot_2020-04-30_at_4.30.48_PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/45c80781-537b-4111-9090-0494fd618707/Screen_Shot_2020-04-30_at_4.30.48_PM.png)

### 6. Select at least two reviewers

1. Request reviews from at least 2-4 engineers (you can request me (my GH username is @idjevm)  and I will request others if you don't know who to request)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/3c0a51f0-40b5-4c79-8f72-e00773159ba9/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/3c0a51f0-40b5-4c79-8f72-e00773159ba9/Untitled.png)

### 7. Link the project

1. Link the project on the right column when you are creating the PR, so that way it will be automatically removed from our backlog.

![test](https://share.getcloudapp.com/04uYywx5)

### 8. Click on "Create a pull request" or if it is not fully ready , you can create it as a Draft Pull Request, so others can see it and suggest changes

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b5e8d078-12bd-417d-9f57-aac3c52befcf/Screen_Shot_2020-04-30_at_4.31.35_PM.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b5e8d078-12bd-417d-9f57-aac3c52befcf/Screen_Shot_2020-04-30_at_4.31.35_PM.png)

### 9. After reviewers review your PR and everything looks good, your PR  will be merged into master! 🌟