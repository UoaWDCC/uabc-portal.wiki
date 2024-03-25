## Year Plan

## Sprint Structure

## Ticket Lifecycle
### Step 1. Pick a ticket from the board
To start working on a ticket, head to the project board under `Current Sprint` and pick a ticket from the `To Do` section
<img width="556" alt="image" src="https://github.com/UoaWDCC/uabc-portal/assets/119282717/a6fbcc73-f799-49da-a65d-2edbb0cea59b">

Open up the ticket and assign yourself.
<img width="948" alt="image" src="https://github.com/UoaWDCC/uabc-portal/assets/119282717/b8d1de14-d894-43f5-8374-fc4722901d23">

### Step 2. Creating a branch

To start working on a ticket, you need to create a branch. This is where all your changes will be made.

To create a branch, use `git checkout -b <UABC-123-your-branch-name>`

Where `123` describes the ticket number that you are working on and `your-branch-name` is an appropriate name that describes the ticket. Note that the branch name should be lowercase and hyphenated.


### Step 3. Committing your changes

Once you have made some changes, you can make your commits to save your changes. You will first need to stage all changes, commit, and then push to remote.
You can either do this through the VSCode interface, GitHub Desktop, or with your CLI. 

**Through VSCode:**

Stage all changes\
<img width="205" alt="image" src="https://github.com/UoaWDCC/uabc-portal/assets/119282717/3e44a460-5334-4ab0-b44b-16f326f0d2c8">

Enter a commit message and commit\
<img width="236" alt="image" src="https://github.com/UoaWDCC/uabc-portal/assets/119282717/954095fc-2d9c-4516-9074-6a46762d99fb">

Push changes to remote\
<img width="187" alt="image" src="https://github.com/UoaWDCC/uabc-portal/assets/119282717/09fe0dd7-2187-43a7-9f55-d70c1c0741ea">


**Through CLI:**

Use `git add .` to stage all changes, `git commit -m "message"` to commit changes, and `git push -u origin <branch>` (where `<branch>` is the name of your branch) to push changes to remote.

Note that once you set the upstream branch with `git push -u origin <branch>`, you can just use `git push` with consecutive pushes.

<img width="600" alt="image" src="https://github.com/UoaWDCC/uabc-portal/assets/119282717/acbf8020-c7e3-4db4-ac03-f7967d659a9f">

### Step 4: Create a Pull Request
To submit your changes for approval, you have to create a pull request. To do this, open up to Pull Requests tab

<img width="355" alt="image" src="https://github.com/UoaWDCC/uabc-portal/assets/119282717/e21efb49-c88e-4d9f-ba1d-2f17610e4313">

Select your branch as the `compare` branch

<img width="953" alt="image" src="https://github.com/UoaWDCC/uabc-portal/assets/119282717/8a857924-156a-4df5-9a74-26320cb5b220">

and in the description, enter `closes #112`. Replace the number `112` with your ticket number. This links your ticket to the PR.

<img width="645" alt="image" src="https://github.com/UoaWDCC/uabc-portal/assets/119282717/21b37f03-6144-4edf-8501-de81850621ba">

You should see in the sidebar that the PR is now linked to the issue

<img width="254" alt="image" src="https://github.com/UoaWDCC/uabc-portal/assets/119282717/c5c6737b-908c-4365-ab3c-05bc8a82c6ae">

### Step 5: Merging your changes
Once you have committed all desired changes, get someone else to review your code. This should be someone who has not worked on the branch before so we can identify any coding mistakes.

<img width="757" alt="image" src="https://github.com/UoaWDCC/uabc-portal/assets/119282717/a372382e-8e9c-46bf-a8c8-0f1c7167de9c">


If all status checks pass, congrats! You can now merge your code!