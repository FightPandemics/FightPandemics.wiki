### 1. Push your local feature/branch to GitHub

#### Before you create a new branch, make sure you have done a `git pull origin staging` to have the latest changes from the remote branch

- Name your branch `feature/<issuenumber>`, where `<issuenumber>` is the issue number of what you are working on (i.e `feature/1234`). If it is a change that can be tested on the Build URL and is visible, please be sure to follow the naming convention to ensure that there will be a build URL. Do not include underscores on your branch name, this will cause the branch not to be deployed on the Build URL and/or skip some checks. As long as you have the `feature/` prefix + the `issuenumber` on the beginning and no underscores then you should be good to go. Please do not create a branch with a name that is longer than 40 chars, this will cause terraform to break when building the Build URL.
- Check the files that you are committing are the only changes that you want to add. DO NOT modify the `package.json` or `package-lock.json` files, unless you are adding a new library that is needed for the service/feature.

    `git push --set-upstream origin feature/<issuenumberhere>`

- Make sure the format of your branch is `feature/<issuenumberhere>`
    - If it's not, on the same branch, run `git checkout -b feature/<issuenumberhere>`
    - Then push it to GitHub with the first command above

### 2. Go to the repo, you should see your push in the "Pull requests" tab, then click "Compare & pull request"

![](https://p81.f1.n0.cdn.getcloudapp.com/items/NQug4Gx1/Image%202020-07-03%20at%204.02.43%20AM.png?v=c70c75889e1130681e9ddc03df7f5bf5)

### 3. Add a meaningful title and follow the instructions in the text body which are also to ensure you have followed all the steps needed

![](https://p81.f1.n0.cdn.getcloudapp.com/items/12uNRZ7g/Image%202020-07-03%20at%204.09.16%20AM.png?v=44f6c83c1b114e6c1a60ffa45468a281)

### 4.  Link it to the respective issue

- Link the proper issue / you can do this by using the right column when creating a PR or by using keywords such as `fixes`, `fixing`, `closing`, `closes`, or `resolves`, if you use these words, it will be automatically linked to the issue you mention on the description.
i.e `This PR resolves #182`
- For more info refer to the [official instructions from Github](https://help.github.com/en/github/managing-your-work-on-github/linking-a-pull-request-to-an-issue)

![](https://p81.f1.n0.cdn.getcloudapp.com/items/lluJgpOG/Image%202020-07-03%20at%204.13.18%20AM.png?v=6b9ec0c8788a37cf04ca2ea59998526c)

### 5. Scroll down to review your changes, and make sure the files and changes are the only things that are being committed

- Check the files that you are committing are the only changes that you want to add. DO NOT modify the `package.json` or `package-lock.json` files, unless you are adding a new library that is needed for the service/feature.

![](https://p81.f1.n0.cdn.getcloudapp.com/items/JruLprWJ/Image%202020-07-06%20at%207.29.20%20AM.png?v=b2cf51ec55293c794e7799290a69e106)

### 6. Select at least two reviewers

1. Request reviews from at least 2-4 engineers (you can request me (my GH username is @idjevm)  and I will request others if you don't know who to request)

![](https://p81.f1.n0.cdn.getcloudapp.com/items/7KumzKmm/Image%202020-07-06%20at%207.30.29%20AM.png?v=b6c62e6a303a778deab20bea8260ba33)

### 7. Link the project

1. Link the project on the right column when you are creating the PR, so that way it will be automatically removed from our backlog when the PR is merged.

![](https://p81.f1.n0.cdn.getcloudapp.com/items/WnubmjJw/Image%202020-07-06%20at%207.31.19%20AM.png?v=cb52bcd4c1cd471c3c053b73ced303eb)

### 8. Click on "Create a pull request" or if it is not fully ready, you can create it as a Draft Pull Request, so others can see it and suggest changes

![](https://p81.f1.n0.cdn.getcloudapp.com/items/Qwul8pkl/Image%202020-07-06%20at%207.32.15%20AM.png?v=c2ebbc7d4bf86acedbcafdfcc0cbff47)

### 9. After reviewers review your PR and everything looks good, your PR  will be merged into `staging` branch! 🌟