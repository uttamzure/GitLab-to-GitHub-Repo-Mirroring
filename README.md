#  GitLab ↔️ GitHub Repository Mirroring


## 📌 Project Overview

This project explains how to set up push mirroring between GitLab and GitHub.

The main idea is that when code is pushed to GitLab, it is automatically updated in GitHub. This keeps both repositories synchronized without any manual work.

 This project helps in:
- Maintaining backup of code
- Ensuring redundancy
- Improving collaboration
- Automating the workflow

## 🚀Objective

- Securely authenticate using GitHub Personal Access Token
- Automate repository synchronization
- Maintain backup and redundancy across platforms
- Improve DevOps workflow efficiency

# Architecture Diagram :-
![Reference Image](./img/Architecture%20Diagram.png)
#

## Technologies Used :-

* Git

* GitLab

* GitHub

* HTML (for testing sync)
#
#  Implementation Steps :-

##  Step 1: Create Repository in GitHub

Create a new repository in GitHub and initialize it with a README file.

![Reference Image](./img/Create_Repo_GitHub.png)


##  Step 2: Create Personal Access Token (Classic)

Go to:

GitHub → Settings → Developer Settings → Personal Access Tokens → Tokens (classic) → Generate New Token

Grant required permissions (repo access recommended).

![Reference Image](./img/token2.png)


![Reference Image](./img/personal_access_token.png)

After generating the token, copy it immediately. You will use it as a password in GitLab mirror configuration.


##  Step 3: Create Blank Project in GitLab

1. Go to GitLab
2. Click **New Project**
3. Choose **Blank Project**
4. Initialize repository with README


![Reference Image](./img/create%20blank_page.png)



##  Step 4: Add New Mirror Repository in GitLab

Go to:

Project

⬇

Settings

⬇

Repository

⬇

Mirroring Repositories

Click **Mirror Repository**

Use this format for Git repository URL:
https://<GITHUB_USERNAME>@github.com/<GITHUB_USERNAME>/<GITHUB_REPO>.git

![Reference Image](./img/add%20mirror%20repository.png)



##  Step 5: Use GitHub Token as Password

When prompted for password:

- Username → Your GitHub username
- Password → Paste GitHub Personal Access Token

![Reference Image](.//img/usename_password.png)


Click **Mirror repository** to complete setup.

![Reference Image](./img/mirroring_repository.png)

## 🔹 Step 6: Clone GitLab Repository & Push Code

Clone repository:

```bash
git clone https://gitlab.com/<GITLAB_USERNAME>/<GITLAB_REPO>.git
cd <REPO_NAME>
```
![Reference Image](./img/git%20clone%20repository.png)
Create and push a file:
```bash
added index.html
```

Add content: 
```bash
<h1>This is my mirror repo project</h1>
```
![Reference Image](./img/html.png)

Commit and push: 
```bash
git add index.html
git commit -m "index.html file added"
git push -u origin main
```

##  Output Verification

1. File in GitLab Repository

![Reference Image](./img/4.png)

2. Add Any One File and Push on GitLab

![Reference Image](./img/push_gitlab.png)

3. Done Successfully (Mirrored to GitHub)

![Reference Image](./img/github_repository.png)

Now the same file will automatically appear in your GitHub repository because of push mirroring.


## Conclusion

This project successfully demonstrates how to configure automated push mirroring between GitLab and GitHub.

By implementing GitLab Push Mirroring:

* Every commit pushed to GitLab is automatically synchronized with GitHub
* Repository backup and redundancy are ensured
* Cross-platform collaboration becomes seamless
* Manual duplication of code is eliminated
* Workflow becomes automated, secure, and efficient
