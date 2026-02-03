# Git and Gitlab practical assignment

## GitHub & GitLab Collaboration & Workflow Setup

### Part 1: GitHub Tasks
#### Subtask 1: Repository Setup
Create two repositories on GitHub:
- One public
- One private

    ![](./IMG/clone%20public.png)



#### Subtask 2: Local Development
- Clone both repos on your local machine using HTTPS.
- In the private repo:

    ![](./IMG/clone%20pvt.png)

- Create a branch called dev .

    ![](./IMG/dev.png)

- Add a few files (e.g., index.html , readme.md ) and make at least two commits.

    ![](./IMG/file-create.png)

- Push the dev branch to GitHub.

#### Subtask 3: Collaboration Workflow
- On GitHub, create a Pull Request (PR) to merge dev into main .
    ![](./IMG/pull%20request.png)

- Review and merge the PR.

    ![](./IMG/merge%20request.png)

- Verify that changes are reflected in the main branch after merging

    ![](./IMG/verify.png)

--- 

### Part 2: GitLab Tasks

#### Subtask 4: GitLab Repository Setup
- Create a private repository on GitLab.

    ![](./IMG/gitlab-repo.png)

- Clone it on your local machine using SSH (not HTTPS).

    ![](./IMG/gitlab-clone.png)

- Create a simple project structure (e.g., src/app.py , docs/guide.md )

    ![](./IMG/file-gitlab.png)


#### Subtask 5: Repository Mirroring
- Create a mirror setup:

    ![](./IMG/http-repo-gitlab.png)

- Set the GitHub private repo as the mirror of your GitLab repo.

     ![](./IMG/push-mirror.png)


- Push some changes to GitLab and verify if the changes reflect in GitHub
automatically    

    ![](./IMG/output-github.png)

    ![](./IMG/output-gitlab.png)

#### Subtask 6: Access Control
- Invite your friend to the GitLab private repository:

    ![](./IMG/Screenshot%202026-02-03%20194115.png)


- Assign them the Guest role initially, observe the access.

    ![](./IMG/Screenshot%202026-02-03%20194218.png)


- Then change their role to Developer, and let them push one file.

    ![](./IMG/Screenshot%202026-02-03%20194233.png)