---
layout: doc
title: Use Git and GitHub with Xcode
description: Put an Xcode project under Git, back it up to GitHub, and use branches and merges from inside Xcode.
byline: "For iOS and macOS developers who are new to Git. Applies to Xcode 15 and later."
permalink: /writing/xcode-git-guide/
pdf: /writing/samples/Use_Git_and_GitHub_with_Xcode.pdf
last_updated: December 2026
---

{: .lead}
This guide shows you how to track an Xcode project with Git and keep a copy on GitHub. You set up the repository once, then follow a short daily routine: pull, commit, push. Later sections cover branches, merge conflicts and common errors.

You do most of the work in Xcode. Terminal appears only where Xcode has no equivalent, or as a fallback.

* Table of contents
{:toc}

## Before you start

You need:

- A Mac with Xcode 15 or later. Xcode 15 moved the source control commands into the **Integrate** menu; older versions use a **Source Control** menu and lay out some screens differently.
- A GitHub account.
- About 20 minutes for the one-time setup.

Xcode includes Git, so you don't need to install it separately. To confirm, open Terminal and run:

```sh
git --version
```

Terminal prints a version, such as `git version 2.39.5 (Apple Git-154)`. If macOS asks to install the command line developer tools instead, click **Install**, wait for it to finish, and run the command again.

## Key terms

| Term | Meaning |
|---|---|
| Repository (repo) | A project folder whose history Git tracks. |
| Commit | A saved snapshot of your files, with a message that describes what changed. |
| Stage | Mark a change to include in the next commit. Since Xcode 15, Xcode commits only staged changes. |
| Remote | A copy of the repository hosted elsewhere, such as on GitHub. By convention the main remote is named `origin`. |
| Push | Upload your local commits to the remote. |
| Pull | Download commits from the remote and apply them to your copy. |
| Branch | A separate line of work. New Xcode projects start on a branch named `main`. |
| Merge | Combine the commits from one branch into another. |
| Merge conflict | A merge that Git can't finish on its own because both branches changed the same lines. |

### How Xcode actions map to Git

Xcode runs standard Git operations for you. Error messages still use Git's terms, so this table helps when you troubleshoot.

| In Xcode | Git equivalent |
|---|---|
| **Integrate > Commit**, then **Stage All** and **Commit** | `git add` then `git commit` |
| **Integrate > Push** | `git push` |
| **Integrate > Pull** | `git pull` |
| **Integrate > Fetch Changes** | `git fetch` |
| **Integrate > Stash Changes** | `git stash` |
| **Branch from "main"** in the Source Control navigator | `git switch -c <name>` |
| **Switch** in the Source Control navigator | `git switch <name>` |
| **Merge "feature" into "main"** | `git merge feature` (while on `main`) |

## Set up Xcode for Git

Do these steps once per Mac.

### Set your author name and email

Every commit records who made it. Set this before your first commit so the history shows your name.

1. Choose **Xcode > Settings**, then click **Source Control** in the sidebar.
2. Turn on **Enable source control** if it's off.
3. Click **Git settings**.
4. Enter your **Author name** and **Author email**. To keep your personal email private, use the `noreply` address shown in your GitHub email settings.

### Add your GitHub account

Xcode needs your GitHub account to create repositories and push to them. GitHub doesn't accept your account password for Git operations, so Xcode signs in with a personal access token.

1. Choose **Xcode > Settings** and click **Accounts**, then click **Add** (**+**).
2. Select **GitHub**, then click **Continue**.
3. Click **Create a Token on GitHub**. GitHub opens in your browser.
4. In GitHub, give the token a name such as `Xcode on MacBook`, choose an expiry date, and click **Generate token**.
5. Copy the token, paste it into the **Token** field in Xcode, and click **Sign In**.

GitHub shows the token only once. If you lose it, generate a new one and sign in again.

## Create the local repository

Pick the option that matches your project.

### Option A: New project

1. Choose **File > New > Project**, pick a template, and click **Next**.
2. Enter the project details and click **Next**.
3. In the save dialog, select **Create Git repository on my Mac**, then click **Create**.

Xcode creates the project folder, starts a repository in it, and commits the starter files for you. You don't need to make a first commit yourself.

### Option B: Existing project

1. Open the project in Xcode.
2. Add a `.gitignore` file to the project folder before you commit anything. See [Keep build files out of the repository](#keep-build-files-out-of-the-repository).
3. Choose **Integrate > New Git Repository**, select the project, and click **Create**.

Xcode creates the repository and commits your existing files.

### Keep build files out of the repository

Xcode writes personal settings and build output into your project folder. These files change constantly and cause pointless merge conflicts, so tell Git to ignore them.

Create a file named `.gitignore` in the project folder (the folder that contains the `.xcodeproj` file) with this content:

```gitignore
# Xcode user settings and build output
xcuserdata/
DerivedData/
build/
*.xcuserstate

# macOS
.DS_Store
```

Then stage and commit it like any other change. GitHub keeps a fuller template for Swift projects in its [gitignore repository](https://github.com/github/gitignore/blob/main/Swift.gitignore).

> If these files are already in a commit, adding them to `.gitignore` doesn't remove them. Run `git rm -r --cached xcuserdata` in Terminal from the project folder, then commit the change.

## Connect the project to GitHub

Do this once per project.

### Create a new GitHub repository from Xcode

Use this when the project doesn't exist on GitHub yet.

1. Open the Source Control navigator (<kbd>Command</kbd>+<kbd>2</kbd>) and click the **Repositories** tab.
2. Expand your repository so you can see the **Remotes** folder.
3. Control-click **Remotes** and choose **New "*ProjectName*" Remote**.
4. Choose your GitHub account, keep the repository name or change it, and set the visibility. **Private** suits personal projects.
5. Leave the remote name as `origin` and click **Create**.

Xcode creates the repository on GitHub and links your project to it as `origin`.

### Connect to an existing GitHub repository

Use this when the repository already exists on GitHub, for example because a teammate created it.

1. On the repository's GitHub page, click **Code** and copy the HTTPS URL.
2. In the Source Control navigator, click the **Repositories** tab.
3. Control-click **Remotes** and choose **Add Existing Remote**.
4. Enter `origin` as the name, paste the URL, and click **Add**.

If the GitHub repository already has files, such as a README, pull before you push. See [Push is rejected](#push-is-rejected).

### Push your first commits

1. Choose **Integrate > Push**.
2. Check that the branch is `main` and the remote is `origin`, then click **Push**.
3. Open the repository on GitHub and refresh the page. Your files and commit messages appear.

## Daily workflow

Repeat this loop for each piece of work:

1. **Pull** to start from the latest version.
2. Make a small, related set of changes.
3. **Review**, **stage** and **commit** them.
4. **Push** to back them up on GitHub.

### Pull the latest changes

Pull before you start, especially if you work on more than one Mac or with other people. Starting from the latest version is the simplest way to avoid conflicts.

1. Choose **Integrate > Pull**.
2. Select the branch and click **Pull**.

If you have uncommitted changes, Xcode asks whether to stash them first. Choose to stash, and Xcode puts them back after the pull.

### Review your changes

Xcode marks every file you change since the last commit: **M** for modified and **A** for added in the Project navigator, plus a change bar in the editor gutter.

To see exactly what changed in a file, select it and click the **Enable Code Review** button above the editor (**View > Show Code Review**). Build and run the project before you commit, so that each commit leaves the app working.

### Stage and commit

1. Choose **Integrate > Commit**. Xcode opens the **Changes** tab of the Source Control navigator.
2. Stage what you want in this commit:
   - To include everything, click **Stage All**.
   - To include only some changes, click a change bar and choose **Stage Change**, or use the button at the right of a file name to stage the whole file.
3. Type a commit message.
4. Click **Commit**. To commit and push in one step, choose **Commit and Push** from the **Commit** pop-up menu instead.

The commit button stays dimmed until you enter a message.

**Write useful commit messages.** Describe what the change does, in the imperative mood, in about 50 characters:

- `Add workout timer screen`
- `Fix crash when camera permission is denied`
- `Rename title on the home screen`

Avoid messages such as `update` or `fix stuff`. In six months, the message is all you have to find the change.

### Push your commits

When you commit without pushing, your commits exist only on your Mac. Push at least once per working session so GitHub holds a backup.

1. Choose **Integrate > Push**.
2. Select the branch and click **Push**.

An up arrow and a number next to the branch in the Source Control navigator show how many commits are waiting to be pushed.

## Work on a branch

A branch keeps unfinished work away from `main`, so `main` always builds. Use one for every feature or fix that takes more than one commit.

### Create a branch

1. In the Source Control navigator, click the **Repositories** tab and expand **Branches**.
2. Control-click **main** and choose **Branch from "main"**.
3. Enter a name that says what the work is, such as `feature/workout-timer` or `fix/camera-permission`. Branch names can't contain spaces.
4. Click **Create**. Xcode switches to the new branch, so your next commits go there.

Commit and push on the branch as usual. The first push creates the branch on GitHub.

### Switch branches

Control-click a branch in the **Branches** folder and choose **Switch**.

Xcode won't switch while you have uncommitted changes. Commit them, or choose **Integrate > Stash Changes** to set them aside. To get stashed work back, expand **Stashed Changes** in the **Repositories** tab, Control-click the stash, and choose **Apply Stashed Changes**.

### Merge a branch into main

When the work on the branch is finished and tested:

1. Push the branch so GitHub has your latest commits.
2. Switch to `main`.
3. Choose **Integrate > Pull** so `main` is up to date.
4. In the **Branches** folder, Control-click your branch and choose **Merge "*branch*" into "main"**.
5. If Xcode reports conflicts, resolve them. See [Resolve a merge conflict](#resolve-a-merge-conflict).
6. Build and run the app to confirm the merged code works.
7. Choose **Integrate > Push** to update `main` on GitHub.

> On a team, you usually merge through a pull request on GitHub instead, so that someone reviews the change first. Push your branch, then open the pull request from the repository page on GitHub.

## Resolve a merge conflict

A conflict happens when both branches change the same lines, and Git can't tell which version you want. Xcode stops the merge and shows the conflicting files side by side.

1. Select a conflicting file in the list.
2. In the gutter between the two versions, click the question mark (**?**) next to the first conflict.
3. Choose how to resolve it:

   | Choice | Result |
   |---|---|
   | **Choose Left** | Keep only the left version. |
   | **Choose Right** | Keep only the right version. |
   | **Choose Left Then Right** | Keep both, left version first. |
   | **Choose Right Then Left** | Keep both, right version first. |

4. Repeat for every conflict in every file. Xcode enables the **Merge** button when none are left.
5. Click **Merge**.
6. Build and run the app. A merge that resolves cleanly can still break the build if both versions were kept.

To back out instead, click **Cancel**. Xcode restores the branch to how it was before the merge.

## Use Terminal instead

If Xcode can't do a step, or you prefer the command line, these commands put an existing project on GitHub. Run them from the folder that contains the `.xcodeproj` file.

```sh
cd ~/Developer/MyApp            # your project folder
git init
# create .gitignore first (see "Keep build files out of the repository")
git add .
git commit -m "Create initial project"
git branch -M main              # make sure the branch is named main
git remote add origin https://github.com/<your-username>/MyApp.git
git push -u origin main
```

Create the empty repository on GitHub before the `git remote add` step. The `-u` flag tells Git to remember `origin` as the default, so later you can run plain `git push` and `git pull`.

Terminal doesn't use the account you added to Xcode. When Git asks for a password, paste a personal access token instead, or sign in once with [GitHub CLI](https://cli.github.com/) (`gh auth login`) or an SSH key.

## Troubleshooting

### Integrate menu commands are dimmed

- **Source control is turned off.** In **Xcode > Settings > Source Control**, turn on **Enable source control**.
- **The project isn't in a repository.** Choose **Integrate > New Git Repository**.
- **You opened the project from the wrong folder,** such as a copy outside the repository. Close it and open the `.xcodeproj` from inside the repository folder.

### `fatal: not a git repository`

Terminal is in a folder that isn't inside a repository. Change to the project folder and check that it contains a `.git` folder:

```sh
cd ~/Developer/MyApp
ls -a
```

If `.git` isn't listed, the project has no repository yet. Create one with Option B in [Create the local repository](#create-the-local-repository).

### Authentication fails when you push

The token Xcode uses has expired or was revoked.

1. In **Xcode > Settings > Accounts**, select your GitHub account.
2. Remove the account with the **−** button.
3. Add it again with a new token. See [Add your GitHub account](#add-your-github-account).
4. Push again.

In Terminal, the equivalent error reads `Support for password authentication was removed`. Use a token, GitHub CLI or SSH, as described in [Use Terminal instead](#use-terminal-instead).

### Push is rejected

The message says the remote contains work that you don't have locally, or in Terminal:

```text
! [rejected]        main -> main (fetch first)
```

Someone, or you on another Mac, pushed commits you haven't pulled. Choose **Integrate > Pull**, resolve any conflicts, then push again. Don't force push to get around this on a shared branch, because it can delete the other person's commits from GitHub.

### Xcode won't switch branches

You have uncommitted changes. Commit them, or stash them with **Integrate > Stash Changes**, then switch.

### Merge conflicts in project.pbxproj

The `project.pbxproj` file inside the `.xcodeproj` package lists every file in the project, so it conflicts whenever two branches add files. Resolve it like any other conflict, usually with **Choose Left Then Right** so both sets of files are kept. Then build. If the project won't open, cancel the merge and add the missing files again by hand after merging the rest.

## Related resources

- [Configuring your Xcode project to use source control](https://developer.apple.com/documentation/xcode/configuring-your-xcode-project-to-use-source-control) (Apple)
- [Tracking code changes in a source control repository](https://developer.apple.com/documentation/xcode/tracking-code-changes-in-a-source-control-repository) (Apple)
- [Organizing your code changes with source control](https://developer.apple.com/documentation/xcode/organizing-your-code-changes-with-source-control) (Apple)
- [Combining code changes in a source control repository](https://developer.apple.com/documentation/xcode/combining-code-changes-in-a-source-control-repository) (Apple)
- [Managing your personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) (GitHub)
- [Pro Git](https://git-scm.com/book/en/v2), the free book on Git
