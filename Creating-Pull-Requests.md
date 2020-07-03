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

![](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F45c80781-537b-4111-9090-0494fd618707%2FScreen_Shot_2020-04-30_at_4.30.48_PM.png?table=block&id=38ca25e7-5877-4485-812d-64fee0f946e5&width=3730&cache=v2)

### 6. Select at least two reviewers

1. Request reviews from at least 2-4 engineers (you can request me (my GH username is @idjevm)  and I will request others if you don't know who to request)

![](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F3c0a51f0-40b5-4c79-8f72-e00773159ba9%2FUntitled.png?table=block&id=74e22065-c6ad-44cd-b947-05a55b9582d5&width=3730&cache=v2)

### 7. Link the project

1. Link the project on the right column when you are creating the PR, so that way it will be automatically removed from our backlog.

![](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2F064c6663-f8d9-473f-afac-d2ff52ba286b%2FScreen_Shot_2020-04-30_at_4.27.54_PM.png?table=block&id=fde2dd54-3746-4042-a84f-aaac3ea4ab4f&width=3730&cache=v2)

### 8. Click on "Create a pull request" or if it is not fully ready , you can create it as a Draft Pull Request, so others can see it and suggest changes

![](https://www.notion.so/image/https%3A%2F%2Fs3-us-west-2.amazonaws.com%2Fsecure.notion-static.com%2Fb5e8d078-12bd-417d-9f57-aac3c52befcf%2FScreen_Shot_2020-04-30_at_4.31.35_PM.png?table=block&id=fddffd17-a596-4160-907e-4abf67f619f6&width=3730&cache=v2)

### 9. After reviewers review your PR and everything looks good, your PR  will be merged into master! 🌟