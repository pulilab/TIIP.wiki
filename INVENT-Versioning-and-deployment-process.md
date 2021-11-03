The following sequence describes the process of creating new INVENT versions and how they arrive to certain servers.

1. [JIRA] {MANUAL} Release version (fix version) is drafted
2. [GIT] {MANUAL} Developer finishes the task, creates a PR. The PR is reviewed and if accepted, it gets merged to `dev`
3. [CIRCLECI] {AUTOMATIC} Automatic deployment is done to the DEV Server
4. [JIRA] {MANUAL} Jira task(s) connected to the PR are moved to the `DEV DONE` column
5. [JIRA] {MANUAL} Jira subtasks and or tasks are assigned to the newly created version from the `DEV DONE` column
6. [GIT] {MANUAL} A Git tag or release is created by tagging the latest `dev` branch
7. [CIRCLECI] {AUTOMATIC} Automatic deployment is done to the QA Server
8. [CIRCLECI] {AUTOMATIC} If deployment is a success, the last step is to fetch the tag number from the current commit and write this version number to an environment file [django/.env]
9. [JIRA] {MANUAL} Jira task(s) connected to the PR are moved to the `TEST QA` column
10. [JIRA] {MANUAL} Subtasks are tested on QA and if accepted they are moved to `DONE` column

The `/admin` route on the server will show the corresponding deployed version.

9. [PROD RELEASE] {AZURE - MANUAL} is done by a release engineer manually, ensuring all the tasks that are assigned to the requested version are tested and done.