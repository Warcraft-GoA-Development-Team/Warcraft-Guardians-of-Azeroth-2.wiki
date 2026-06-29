If you're a new developer, read step by step to the _**Guidelines**_ section. We explain how to set the mod and how we work on GitHub. The _**Guidelines**_ have information about working in different fields of the mod and can be read along the way (during working).

# What do we need from developers?
- Be active in the dev chats so we can give feedback and help you!
- [Pick Tasks](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/wiki/How-to-be-Developer-(For-CK3)#picking-tasks) so we're always busy and progressing!
- [Create Tasks](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/wiki/How-to-be-Developer-(For-CK3)#picking-tasks) for yourself and others. If you have a vision of the mod, it's very welcome!

# Developer Workflow (In Short)
- [Pick Task](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/wiki/How-to-be-Developer-(For-CK3)#picking-tasks) or [Create Task](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/wiki/How-to-be-Developer-(For-CK3)#picking-tasks) for yourself
- Open [Branch](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/wiki/How-to-be-Developer-(For-CK3)#opening-branch-and-pr)
- Work-work
- Open [Pull Request](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/wiki/How-to-be-Developer-(For-CK3)#opening-branch-and-pr)
- Request review from `CK3 Testers`
- Get approval
- Merge the PR
- Repeat

# GitHub
First, to understand how GitHub works, I would recommend reading [This](https://guides.github.com/introduction/flow/).

# GitHub Desktop
GitHub Desktop is the easiest program to do it. It has a nice user-friendly interface but lacks some pro-features like conflicting resolving. The desktop is a good choice if you add/fix texts or do small changes. Just don't forget to click **Pull origin** and **Push origin** when you can. How to install it and download the mod is explained [Here](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/wiki/Getting-Early-Version) (if you have already done it, ignore).

Read [These Basics](https://help.github.com/en/desktop/contributing-to-projects/making-changes-in-a-branch) to understand how to open and switch branches, commit. If you work on localization only this will be enough.

If you're familiar with another git client, we don't mind if you use yours instead.

# Picking Tasks
We sort all our tasks as the [Issues](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/issues). You can use labels to find and sort tasks in your fields. Here you can read the [Label List](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/labels).

<details>
<summary>Images</summary>

![](https://i.ibb.co/xzBhT2x/image.png)

</details>

If you're a new developer or looking for an easy task, we encourage you to sort issues with the `good first issue` label. Here's the [Alternative Link](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/contribute).

If you're a developer, you're free to open new issues you want to do in the future. It's a very useful tool!

<details>
<summary>Images</summary>

![](https://i.ibb.co/SVKDm2y/image.png)

</details>

If something isn't clear or you want to speak about the issue, you can use the comment section on each issue.

<details>
<summary>Images</summary>

![](https://i.ibb.co/gWJBh5L/image.png)

</details>

Finally, once you feel you want to work on this issue, assign yourself by clicking the _**Assigners**_ and finding you in the list.

<details>
<summary>Images</summary>

![](https://i.ibb.co/3vLcLbb/image.png)

</details>

# Opening Branch and PR
We separate features from each other on things called [Branches](https://docs.github.com/en/desktop/contributing-and-collaborating-using-github-desktop/managing-branches). So once you take some task, you can open a new branch for it or switch to an existing one.

***We now have an enforced [Naming Scheme](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/wiki/How-to-be-Developer-(For-CK3)#branch-naming-scheme)***

Once you feel like your branch is done, find it in the [Branch List](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/branches), open a [Pull Request](https://docs.github.com/en/desktop/contributing-and-collaborating-using-github-desktop/creating-an-issue-or-pull-request#creating-a-pull-request), write the changelog (it should be short and detailed enough), request reviews from the `CK3 Testers`, assign yourself and relevant labels, and create the PR.

<details>
<summary>Images</summary>

![](https://i.ibb.co/LtdtfGQ/image.png)

</details>

Ping _**CK3 Tester**_ in the `ck3-testing` channel of our Discord to notify the testers we have a new PR to test.

# Branch Naming Scheme
***As of 17/09/2024 we now have an enforced naming scheme for all branches!***   
It is as follows: `feat/<type>/<name>` for features or `fix/<type>/<name>` for fixes. It is case insensitive.

Type is one of the following:
`mixed` for branches containing more than one type  
`code` for code (both PDX Script and Shaders unrelated to the other categories)  
`2D` for 2D art  
`3D` for 3D art  
`map` for map  
`char` for character design  
`l10n` (short for localization) for translation  
`magic` for magic branches  

A branch where you have added a bunch of Stormwind human character DNAs might therefor be named `feat/char/new-stormwind-dna` 

# Guidelines
Before starting work, I would recommend you to read the guidelines for your field. It has the information you will need.
- [Github and General Guidelines](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/wiki/Github-and-General-Guidelines), guidelines explaining how to search files and commit to GitHub.

## Coder
Follow the naming conventions and code style as below:
- [Naming Conventions](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/wiki/Naming-Conventions) - our most up to date guidelines for naming conventions.
- [Coder Guidelines](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/wiki/Coder-Guidelines) - older but still relevant guidelines from our founder.

## 3D Artist
- [Model Guidelines](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/wiki/Model-Guidelines), a bunch of sources on how to make the models for Paradox games. If something isn't clear, feel free to ask the team!

## 2D Artist
- [2D Artist Guidelines](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/wiki/2D-Artist-Guidelines), a collection of sources, tips, and styles for 2D Artists.

## Cartographer
- [Map Guidelines](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/wiki/Map-Guidelines), a compilation of guides and tools for the map modding.

## Character Designer
- [How To Assign DNAs (Portraits) To Characters](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/wiki/How-To-Assign-DNAs-(Portraits)-To-Characters), a full guide about creating DNAs for our characters.
- [Ethnicity Guidelines](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/wiki/Ethnicity-Guidelines), a full guide about creating new ethnicity used to define how our races look.

## Proofreader and Translator
- [Localization Guidelines](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/wiki/Localization-Guidelines), guidelines explaining how the localization works and how we work with it.
- [How to be Tester](https://github.com/Warcraft-GoA-Development-Team/Warcraft-Guardians-of-Azeroth-2/wiki/How-to-be-Tester-(For-CK3)), sometimes we ask you to review (proofread) localization. In such cases, you act as a tester who review only `.yml` files.

# Learning all the Aspects of GitHub
If you're a developer who works on big features, you better know all GitHub's tools. I would recommend reading these guides:
- [Hello World](https://guides.github.com/activities/hello-world/)
- [Issues](https://guides.github.com/features/issues/)
- [Mastering Markdown](https://guides.github.com/features/mastering-markdown/)