**Pull Request WorkFlow**

![pullRequestWorkflow](https://user-images.githubusercontent.com/956227/66427739-e55f8a00-ea14-11e9-9fb6-8f4ac88b9539.png)

when opening a pull request, we run lint, e2e test, unit test, build and deploy to configured state which is 'dev' by default but you can create an environment variable in circleCI with the name of `STAGE_NAME_DEV` and the value of for example 'awesome', which will deploy to awesome.example.com or you can also use the value of `$CIRCLE_PR_USERNAME` which will interpolate the variable to 'githubUsernameWhoOpenedThePR', so it will deploy to githubUsernameWhoOpenedThePR.example.com

**Master Branch Workflow**

![image](https://user-images.githubusercontent.com/956227/70093893-a3705000-1621-11ea-8013-0f53db36424b.png)

 Since the master branch is protected and you can't merge a PR, which had failing e2e, unit, lint or build step, you can "safely" skip the lint, e2e, test steps and just run a build.

**Production Release Workflow**

Once a build is done in the master branch workflow and you decide you want to release that workflow to production, you just click on the approval step and let the deploy-to-production step run.
![image](https://user-images.githubusercontent.com/956227/70093969-d0246780-1621-11ea-81fa-f10b0458db0b.png)
![image](https://user-images.githubusercontent.com/956227/70094010-e3cfce00-1621-11ea-8276-a09cf08ffe9f.png)
![image](https://user-images.githubusercontent.com/956227/70094074-fea24280-1621-11ea-8c64-9217b97e428a.png)

