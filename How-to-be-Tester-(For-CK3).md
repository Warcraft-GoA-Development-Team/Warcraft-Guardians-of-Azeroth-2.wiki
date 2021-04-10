Hello! This article will attempt to explain how one can test and review upcoming features, bug fixes, etc. Don't forget that Keepers do not only find bugs, but they also give feedback. Feel free to share everything with us!
# Cloning the Repository to your Computer
First, you need to make sure you have the GitHub current version of the mod on your computer. You can learn how you can get it in [This Manual](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/wiki/Getting-Early-Version). Remember the details on how to switch branches and view pull requests (PRs), it's very important for Keepers to know how to use these functions.

# Finding Requested Reviews
So, you have a GitHub account, the early version, and you're ready for testing! Most likely, someone has already requested your review. If it's not requested, ask developers where they need your review. You can check review requests in **_Pull requests > Review requests_**. Also, you can visit this page by [Clicking Here](https://github.com/pulls/review-requested).

<details>
<summary>Images</summary>

![](https://i.ibb.co/ys3Q7yk/image.png)
![](https://i.ibb.co/tCJ0bgT/image.png)

</details>

Here you can see Pull Requests where your review is needed. Clicking on them will open a PR. If you're a new tester, I advise you to look for PRs labeled `good first testing`. Do it now!

<details>
<summary>Images</summary>

![](https://i.ibb.co/FqNS3qT/image.png)

</details>

# Preparing for Testing
The first comment (see the screenshot below) is the most important part. It explains all the changes and how to quickly test them. Respect your time! If the first comment isn't clear, write a comment on the PR asking for clarifications. Comment writing is available at the bottom of the PR page.

After the changes are clear to you, it's time to switch your current branch to the branch of the PR. The branch name of the PR is mentioned right after the name of the PR itself (see screenshot below).

<details>
<summary>Images</summary>

![](https://i.ibb.co/2WQXZfZ/image.png)

</details>

Let's open Github Desktop and switch to your branch by selecting one on the list.

<details>
<summary>Images</summary>

![](https://i.ibb.co/4Fg2s4v/image.png)

</details>

Do not forget to **_Fetch_** and **_Pull_** the branch before testing by clicking on the **_Fetch origin_** or **_Pull origin_** button. If after clicking on the **_Fetch origin_** button, you see **_Pull origin_**, it means your branch needs updating. Do it by clicking on this **_Pull origin_** button. It's extremely important to keep your local branch updated, otherwise, you will be working with outdated content. Do **_Fetch_** every time you switch the branch!

The preparations are finished. It's time to start the game and run the early version.

# Testing Tips
[Read information about the Console!](https://ck3.paradoxwikis.com/Console_commands) If you know how to use the console correctly, it will significantly reduce testing time.

# Writing Review
After testing, it's time to write your feedback and mention found bugs.

Let's open the page of the PR we're testing and notice a button called _**Add review**_.

<details>
<summary>Images</summary>

![](https://i.ibb.co/JcTR0hq/image.png)

</details>

It will move you to the page called _**Files changed**_. In addition to the _**Add review**_ button, you can get here by clicking on _**Files changed**_ on the main page of the PR.

So, what do we see here? First of all, there is the comment section and the 3 types of reviews: _**Comment**_, _**Request changes**_ and _**Approve**_. Use _**Approve**_ comment only if you think everything is balanced and bug-free. Otherwise, leave either _**Comment**_ (if it's a general feedback) or _**Request changes**_ (if it's buggy or really unbalanced).

**We strongly recommend** you to check [These Text Tricks](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth/wiki/Text-Tricks-on-GitHub). They will make communication with the developers easy and beautiful for clear and concise.

<details>
<summary>Images</summary>

![](https://i.ibb.co/1mbDVYx/image.png)

</details>

# Reviewing Code
If you're experienced in modding or want to proofread some localization, you can even check the files yourself. They're visible on the _**Files changed**_ page. By clicking on _**+**_ and dragging it down (if you want to select more than one line), you can mention the lines of code in your review.

<details>
<summary>Images</summary>

![](https://i.ibb.co/54rVFqr/image.png)

</details>

You can even suggest some specific change to the line you selected by clicking on **_Insert a suggestion_**. This is especially useful if you want to suggest changing some localization the way you see it.

<details>
<summary>Images</summary>

![](https://i.ibb.co/QkmqS98/image.png)

</details>

### Filtering Localization Files
If your goal is to proofread localization, you can filter files. Being on the _**Files changed**_ page, click on **_File filter..._** and deselect all the file types except `.yml`. It will hide all the files except localization ones.

<details>
<summary>Images</summary>

![](https://i.ibb.co/wyQf5ty/image.png)

</details>

# End Words and Rules
Finalizing the said, your job is to find PRs to review in [This List](https://github.com/pulls/review-requested), read the changelog, test the changes in-game and write your feedback.

**There are a few rules/guidelines we follow:**
1) **Review at least one PR per week! If you are not active for two weeks, we exclude you!** This is necessary for us to keep pace and not stagnate.
2) **If you're an active tester, we will promote you to Senior Keeper.** The senior keepers co-exist together with the developers in the development chat and get a percent of Patreon donations.
3) **TRY TO** review PRs with the highest priority.

That's all! If something isn't clear, Private Message Zumbak on our [Discord](https://discordapp.com/invite/GKTYkFr)! Good luck with testing!