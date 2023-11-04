## Overview

This is an overview of how to branch for an issue and submit a PR.

### 1. Make sure you're on the main branch and have pulled the latest changes.

With your terminal in the root directory of the project, run the following commands:

`git checkout main`

`git pull`

### 2. Create a "feature branch" for the issue that corresponds to the issue # you're working on

For example, if your issue # is #3, create a branch like this: `git checkout -b ss-3-button-component`

![firefox_CaMzdS0V2Q](https://github.com/sleepingbaby/skatescore-frontend/assets/40276139/cdf0398f-b37d-44ab-953e-ceab1b1c7268)

### 3. Once you've made changes on your branch add them to your current commit and commit them

`git add .`

`git commit -m "Description about commit"`

### 4. Then, push your branch up to the repository

`git push -u origin ss-3-button-component`
