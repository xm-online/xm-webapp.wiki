Guide to using **Github action** pipelines: test, build and deploy
1. Open [xm-webapp](https://github.com/xm-online/xm-webapp) repository
2. Click [Pull requests](https://github.com/xm-online/xm-webapp/pulls) and open the desired Pull request
3. Next, in  `Labels` block click on the gear and select the label - **`ci-cd-trigger`**

![Снимок экрана от 2023-06-09 12-01-14](https://github.com/xm-online/xm-webapp/assets/121860859/8b950ed8-195a-4579-b3fa-c7c365515414)

4. After that it will run:
 - **`test-ui`** github action pipeline if PR is not into **`main`** branch
 - **`build-ui`** github action pipeline if PR is into **`main`** branch
5. Then, if You make any changes to the source PR branch, github action will not run until You remove the **`ci-cd-trigger`** label from the `Labels` block and set it again (repeat step 3)
6. The **`deploy-ui`** github action pipeline run after merge or push to **`main`** branch

Also, for new pull requests, the **`ci-cd-trigger`** label must be selected to trigger the **`test-ui`** or **`build-ui`** github action pipeline.
