# [Quickstart for using GitHub Copilot on GitHub.com](https://docs.github.com/en/copilot/get-started/quickstart-for-using-github-copilot-on-github-com)

Understand code and work faster by asking questions and assigning coding tasks to Copilot in the cloud without leaving GitHub.

Who can use this feature?

- Copilot in the cloud is enabled by default for all Copilot plans.

- The agent is available in all repositories stored on GitHub, except repositories owned by managed user accounts and where it has been explicitly disabled.

## Prerequisites

- For Task 1, you need read access to a repository, such as the public [github/docs](https://github.com/github/docs) repository.

- [Setting up GitHub Copilot for yourself](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/enable-copilot/set-up-for-self)

- For Tasks 2 and 3, you need write access to a repository. We recommend using a repository that you own or have permission to make changes to.

- To complete each task in this quickstart, Copilot must be available for your account and enabled for the repository you will use. For setup guidance, see [Enable Copilot](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/enable-copilot).

- To perform Task 3, you need to have GitHub Mobile installed and set up for your account. See GitHub Mobile.

## Task 1: Ask Copilot questions about a repository

1. [Start a session with Copilot](https://github.com/copilot), from the Copilot home page.

2. Below the prompt box, open the Chat session scope picker.

3. Under Work in a repository, search for and select the repository you want to explore.

If you need a repository to try, use the public github/docs repository.
If a specific file, issue, or pull request is relevant, type @ in the prompt box and select it from the suggestions. This gives Copilot a specific place to look for context.

Ask a question about the repository. For example:

Copilot prompt

```
I'm new to github/docs. How is this repository organized,
and where should I start to understand how the site is built?
```

Copilot prompt

```
In /package.json, which scripts look relevant for validating
a change, and what command does each run?
```

To create a prompt from the above examples, select Copy, and paste it into the prompt box. Then press Enter to send the prompt.

Copilot's answer appears in the conversation. Ask a focused question about a file, feature, or error to get a more useful answer.

Ask a follow-up question by typing it in the same prompt box and pressing Enter. The conversation gives Copilot context for your next question.

## Task 2: Request and review a code change

1. Start a session with Copilot, from your Copilot home page.

2. In a repository where you have write access, use the Chat session scope picker and select the repository under Work in a repository.

3. Request a code change. State the result you want and any relevant file or behavior. For example, copy and send this prompt:

Copilot prompt

```
Add a small ASCII art image to the top of the README file.
```

Paste the prompt into the prompt box and press Enter to send it. Copilot works on the task in the background.

Important

Review all Copilot requests for permissions or action, before allowing changes.

4. As Copilot works on the request, you can continue to interact with the session. You can also expand each of the steps Copilot takes in the session log to see the work performed and tools used.

5. When Copilot finishes, it will display the changes above the prompt box, and present an option to create a pull request.

6. Click Changes to view the proposed changes.

7. To make further changes, type a follow-up request in the same prompt box and press Enter. The session retains the context from your earlier prompts.

8. Click Create pull request, then click the View PR link to view your changes.

Proceed to Task 3 to continue your session in GitHub Mobile.
