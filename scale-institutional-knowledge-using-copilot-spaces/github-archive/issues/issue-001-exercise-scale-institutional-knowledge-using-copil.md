# Issue #1: Exercise: Scale institutional knowledge using Copilot Spaces

- **Repository:** `premwizard/skills-scale-institutional-knowledge-using-copilot-spaces`
- **Original URL:** https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/issues/1
- **State:** `closed`
- **Author:** `@github-actions[bot]`
- **Labels:** None
- **Created:** `2026-06-23T09:45:38Z`
- **Updated:** `2026-07-05T13:58:01Z`
- **Closed:** `2026-07-05T13:58:01Z` (by `@github-actions[bot]`)
- **Comments:** 11

---

## Body

## Scale institutional knowledge using Copilot Spaces

<img alt="original github octocat" src="https://octodex.github.com/images/original.png" align="left" height="80px" />

👋 Hey there @premwizard! Welcome to your Skills exercise!

Use Copilot Spaces to share, update, and add content for a central knowledge base

---

✨ **This is an interactive, hands-on GitHub Skills exercise!**

As you complete each step, I’ll leave updates in the comments:

- ✅ Check your work and guide you forward
- 💡 Share helpful tips and resources
- 🚀 Celebrate your progress and completion

Let’s get started - good luck and have fun!

<sub>— Mona</sub>
> <sub> If you encounter any issues along the way please report them [here](https://github.com/skills/scale-institutional-knowledge-using-copilot-spaces/issues).</sub>

---

## Comments

### Comment 1 — `@github-actions[bot]` on `2026-06-23T09:45:53Z`

## Step 1: Create and prime your Copilot Space

In this step you will establish a Copilot Space and give it the minimum context it needs to act as a project management knowledge hub for OctoAcme.

### How does using Spaces affect my usage?

Questions you submit in a space count as Copilot Chat requests.

- If you're a Copilot Free user, this usage counts toward your monthly chat limit.
- If you use Spaces with a premium model, this usage counts toward your premium usage quota. Every question you submit to a premium model counts as one premium request, multiplied by the model's multiplier. For information about the multipliers applied to each model, see [Requests in GitHub Copilot](https://docs.github.com/en/copilot/managing-copilot/understanding-and-managing-copilot-usage/understanding-and-managing-requests-in-copilot#model-multipliers).

- [Use Copilot Spaces](https://docs.github.com/en/copilot/how-tos/provide-context/use-copilot-spaces/)

### 📖 Theory: Using Copilot Spaces as a Knowledge Hub

GitHub Copilot Spaces enables teams to centralize and democratize organizational knowledge by providing a collaborative environment for storing, searching, and refining process documentation. By connecting your repository as a source, Copilot Spaces can index your documentation and issue templates, making them easily accessible and actionable for all team members. This approach reduces single-person dependency risk, accelerates onboarding, and ensures that project management processes are consistent and repeatable.

To get started, you need access to Copilot Spaces and a GitHub Copilot plan with premium request units. Each prompt in a Space counts toward your usage quota, so be mindful of your plan's limits. For more details, see [GitHub Copilot plans](https://docs.github.com/en/copilot/get-started/plans#comparing-copilot-plans) and [Copilot Requests](https://docs.github.com/en/copilot/concepts/billing/copilot-requests).

> [!IMPORTANT]
> If you are using a Copilot free plan or are concerned with impacting usage based billing, use "**Auto**". These models do not consume premium request units. For more information, see [GitHub Copilot plans](https://docs.github.com/en/copilot/get-started/plans#comparing-copilot-plans, [Usage Based Billing for individuals](https://docs.github.com/en/copilot/concepts/billing/usage-based-billing-for-individuals), and [Usage Based Billing for Enterprises and Organizations](https://docs.github.com/en/copilot/concepts/billing/usage-based-billing-for-organizations-and-enterprises).

> [!IMPORTANT]
> Before starting this GitHub Skills exercise make sure
> **Settings** --> **Actions** --> **General** (part way down) shown in the following image
> "**Require approval for first-time contributors who are new to GitHub**"

<img width="50%" alt="copilot-spaces-create-space" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/settings-actions-general-approvals.png?raw=true" />

### ⌨️ Activity: Create your OctoAcme Project Management Hub Copilot Space

1. Navigate to GitHub Copilot Spaces https://github.com/copilot/spaces (ensure you have access to this feature)
1. Click **Create Space** button
1. Name your Space:

   > ```text
   > OctoAcme Project Management Hub
   > ```

1. Click **Create Space**

   <img width="50%" alt="copilot-spaces-create-space" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/copilot-spaces-create-space.png?raw=true" />

   Add a description:

      > ```text
      > Centralizing and democratizing project management knowledge
      > for the OctoAcme organization
      > ```

      <img width="50%" alt="copilot-spaces-description" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/copilot-spaces-description.png?raw=true" />

### ⌨️ Activity: Add instructions to your Copilot Space

1. In your newly created Copilot Space, look for the **Instructions** box and click in the **Instructions** box

   <img width="50%" alt="copilot-spaces-instructions" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/copilot-spaces-instructions.png?raw=true" />

1. Add the following instructions to provide context about the repository and its purpose

   > ```markdown
   > ## Program process documents
   >
   > - Stored in `docs/`
   >
   > ### Purpose of this Copilot Space
   >
   > - Centralize scattered project management knowledge in Copilot Spaces
   > - Convert tacit team insights into searchable, versioned artifacts
   > - Give all team members equal access to processes, decisions, and rationale
   > - Connect a repository as a structured knowledge source
   > - Extract, refine, and standardize workflows collaboratively
   > - Feed validated improvements back into living documentation
   > - Accelerate onboarding and reduce single-person dependency risk
   > - Enable consistent, repeatable project execution
   >
   > ## Issue templates for program process documents
   >
   > - Stored in `.github/ISSUE_TEMPLATE/`
   > ```

   It should look something like this when you're done:

   <img width="50%" alt="copilot-spaces-instructions-detail" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/copilot-spaces-instructions-detail.png?raw=true" />

1. Click **Save**

### ⌨️ Activity: Add your cloned repository as a source repository to your Copilot Space

1. In your newly created Copilot Space, look for the <img width="15%" alt="add-sources-button" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/add-sources-button.png?raw=true" /> button
1. Click **Add files from repository**
   - Copy and paste your GitHub repository for this exercise called out below.
   - You can also type the name in the search and it will come up as well or copy/paste the name below.

     > ```text
     > premwizard/skills-scale-institutional-knowledge-using-copilot-spaces
     > ```

   - This gives Copilot access to the project management documentation and processes in the repository

1. Select the `docs` and the `.github/ISSUE_TEMPLATE` folders and click **Add**
1. Verify the repository appears in your sources list

   <img width="30%" alt="add-sources" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/add-sources.png?raw=true" />
   <img width="30%" alt="add-sources-repository" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/add-sources-repository.png?raw=true" />
   <img width="30%" alt="add-sources-repository-files" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/add-sources-repository-files.png?raw=true" />

### ⌨️ Activity: Create an issue in the repository for a README for OctoAcme Project Management Docs

- In the conversation interface for Copilot, prompt the following:

  > ![Static Badge](https://img.shields.io/badge/-Prompt-text?style=social&logo=github%20copilot)
  >
  > ```prompt
  > Create an issue in the repository premwizard/skills-scale-institutional-knowledge-using-copilot-spaces for a README for OctoAcme Project Management Docs
  > that has links to all the docs in the docs folder.
  > - The README should also contain a brief summary of the project management processes used by OctoAcme.
  > - Make sure README, project management processes summary, and links are in the title of the issue.
  > - Use the "Add Content to Project Management Process Docs" template.
  >  - Which process document do you want to update? "<new document>"
  >  - Fill in the other fields
  > ```

You can then add this issue to your repository by clicking the **Create** button.

> [!NOTE]
> If an issue is not created, click the **Retry** button shown below

<img width="215" alt="Retry button to regenerate an issue in Copilot Space" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/retry-copilot-space.png?raw=true" />

<details>
<summary> 📷 Show screenshot of the issue draft</summary>

<img width="50%" alt="readme-issue-drafted" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/readme-issue-drafted.png?raw=true" />

</details>
You can copy or open the link in a new tab to see the newly created issue

<details>
<summary> 📷 Show screenshot of the created issue</summary>

<img width="50%" alt="readme-issue-created" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/readme-issue-created.png?raw=true" />

</details>

<details>
<summary>Having trouble? 🤷</summary>

- Make sure you have access to GitHub Copilot Spaces and that your repository is added as a source
- The repository should be publicly accessible for Copilot to index it
- Repository indexing can take seconds to minutes depending on size

</details>

### Comment 2 — `@github-actions[bot]` on `2026-06-23T09:45:54Z`

<img src="https://octodex.github.com/images/supportcat.png" align="right" height="100px" />

Please, follow the steps above.  
I'll watch your progress in the background to provide feedback. 🧐

### Comment 3 — `@github-actions[bot]` on `2026-07-05T13:37:56Z`

<img src="https://octodex.github.com/images/Professortocat_v2.png" align="right" height="100px" />

🎉🎉🎉  Nice work! Everything is perfect! 🎉🎉🎉   
Preparing content for step 2! One moment... 🤓

### Comment 4 — `@github-actions[bot]` on `2026-07-05T13:37:57Z`

## Step 2: Explore & summarize project management processes and create a README

In this step you will:

- Explore the process docs in the docs/ folder (e.g., project-lifecycle.md, roles-responsibilities.md, communication-plan.md)
- Generate a 3–4 paragraph summary in your Copilot Space (workflows, roles, communication, quality)
- Use that summary to create/attach the existing issue about the README
- Create a pull request adding a README that links all process docs and includes the brief overview

### 📖 Theory: Attaching issues and assigning to the GitHub Copilot Cloud Agent

While reading, note:

- End-to-end workflow stages and handoffs
- Defined roles/personas and responsibilities
- Decision / escalation points
- Communication cadences and channels
- Quality gates, reviews, and acceptance criteria

You will use the prompts below to:

1. Summarize the docs
2. Attach the prior issue
3. Generate a PR adding a docs/ README with links + overview

Proceed to the activities and run the provided prompts in your Copilot Space.

> [!IMPORTANT]
> If you are using a Copilot free plan or are concerned with impacting premium usage quotas, use a **0x** model or **Auto** if available. These models do not consume premium request units. For more information, see [GitHub Copilot plans](https://docs.github.com/en/copilot/get-started/plans#comparing-copilot-plans) and [Copilot Requests](https://docs.github.com/en/copilot/concepts/billing/copilot-requests).

### ⌨️ Activity: Explore the project management process docs and Summarize in your Copilot Space

1. Generate a summary. Should be 3-4 paragraphs covering the main processes OctoAcme uses for project management.

   Open your Copilot Space you created in the previous step. https://github.com/copilot/spaces and select **Yours** and select **"OctoAcme Project Management Hub"**

   <img width="50%" alt="copilot-spaces-yours" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/copilot-spaces-yours.png?raw=true" />

2. Start a new conversation in the Copilot Space and prompt the following:

   <img width="70%" alt="copilot-spaces-conversation-summary" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/copilot-spaces-conversation-summary.png?raw=true" />

   > ![Static Badge](https://img.shields.io/badge/-Prompt-text?style=social&logo=github%20copilot)
   >
   > ```prompt
   > - Create a 3-4 paragraph summary of the project management processes used by OctoAcme
   >   based on the documentation in the docs folder of this repository.
   > - Focus on key workflows, personas/roles, communication strategies, and quality assurance practices.
   > ```

   <details>
   <summary> 📷 Show screenshot of the conversation output</summary>

   <img width="50%" alt="copilot-spaces-conversation-summary-output" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/copilot-spaces-conversation-summary-output.png?raw=true" />

   </details>

### ⌨️ Activity: Attach an issue and create a pull request for the Copilot Cloud Agent

In this activity, you will connect the issue you created in Step 1 to your Copilot Space conversation and use the Copilot Cloud Agent to automatically create a pull request.

1. **Find your issue number**: Go to [https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/issues](https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/issues) and note the issue number from Step 1 (it should be about creating a README for project management docs)

2. **Attach the issue to your conversation**: In your Copilot Space, type the following (replace `#` with your actual issue number):

> [!IMPORTANT]
> After typing the issue reference below, press **\<SHIFT\> + \<ENTER\>** to add it to the conversation without sending the message yet.

   ```text
   @premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/issues/#
   ```

   (Example: if your issue is #2, type `@premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/issues/2`)

3. **Verify the issue is attached**: You should see the issue title and details appear in your conversation

4. **Create the pull request**: Now send this prompt to create the pull request:

   <img width="80%" alt="repository-issue-pr-creation" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/repository-issue-pr-creation-step2.png?raw=true" />

   > ![Static Badge](https://img.shields.io/badge/-Prompt-text?style=social&logo=github%20copilot)
   >
   > ```prompt
   > - Create a pull request based on the attached issue.
   > - The README should also contain a brief overview of the project management processes
   >   used by OctoAcme based on the summary we just created.
   > - The README should be in the `docs/` folder
   > - Add this pull request to the attached issue.
   > - Add premwizard as a reviewer for the pull request
   > ```

> [!NOTE]
> If an issue or pull request is not created, click the **Retry** button shown below

<img width="215" alt="Retry button to regenerate an issue or pull request in Copilot Space" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/retry-copilot-space.png?raw=true" />

5. **Allow the Copilot Cloud Agent**: When prompted, select **Allow** to let the Copilot Cloud Agent work on your repository

   <img width="100%" alt="copilot-cloud-agent-allow" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/copilot-cloud-agent-allow.png?raw=true" />

6. **Monitor progress**: You should receive a notification that the Copilot Cloud Agent is working on your pull request.

   There are two ways you can check the status of the Copilot Cloud Agent working on your pull request

   #### Option 1: Check Pull Requests in your repository

   Go to your repository and click **Pull requests** and select the pull request to see the progress:

      <img width="70%" alt="pull-requests" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/pull-requests.png?raw=true" />

   #### Option 2: Check Agent Sessions in your Copilot Space on the left side under Agent sessions

   You can track the progress of the Copilot Cloud Agent and view details on the left side under **Agent sessions**. Click on the session to see details about the tasks being performed by the agent.

      <img width="40%" alt="agent-session-1" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/agent-sessions-1.png?raw=true" />

   You can get to the pull request that the agent is working on by clicking the link in the session details at the bottom where it says **View pull request**.

      <img width="40%" alt="view-pull-request" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/view-pull-request.png?raw=true" />

7. **Check open pull requests**: We can check pull request status from our **Copilot Space** as well.

   > ![Static Badge](https://img.shields.io/badge/-Prompt-text?style=social&logo=github%20copilot)
   >
   > ```prompt
   > check open pull requests
   > ```

   <img width="40%" alt="check-open-prs" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/check-open-prs-2.png?raw=true" />

   Click the link to the pull request in the Copilot Space to view the PR details and monitor the Copilot Cloud Agent's progress.

> [!NOTE]
> The Copilot Cloud Agent typically takes 5-15 minutes to complete the work. If you want to track the work that the Copilot Cloud Agent is doing from within the pull request, click **View session** <img width="10%" alt="view-session" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/view-session.png?raw=true" /> to watch the progress if desired.

8. **Review and merge**: Once the pull request is ready:

   a. **Submit review**: Leave a comment (optional), click **Approve**, then **Submit review**

      <img width="70%" alt="add-review" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/add-review.png?raw=true" />

      <img width="50%" alt="submit-review" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/submit-review.png?raw=true" />

   b. **Merge**: Select **Ready for review**, then **Merge pull request** and **Confirm merge**

      <img width="50%" alt="ready-for-review" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/ready-for-review.png?raw=true" />
      <img width="50%" alt="merge-pull-request" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/merge-pull-request.png?raw=true" />

<details>
<summary>Having trouble? 🤷</summary>

- **Can't find your issue?** Check the [Issues tab](https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/issues) in your repository for the issue you created in Step 1
- **Issue not attaching?** Make sure you're using the exact format `@premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/issues/#` where `#` is your issue number
- **Copilot Cloud Agent not working?** Ensure you have the necessary permissions to create pull requests in your repository
- **Pull request creation failed?** The issue must be properly attached before the Copilot Cloud Agent can work on it

</details>

### Comment 5 — `@github-actions[bot]` on `2026-07-05T13:37:57Z` (edited `2026-07-05T13:47:49Z`)

## Step 2 - Passed ✅
<img src="https://octodex.github.com/images/inflatocat.png" align="right" height="150px" alt="Inflatocat image indicating the step passed" />

| Status | Description |
| ------ | ----------- |
| ✅ - Pass | Checked if README.md file exists |
| ✅ - Pass | Checked for roles in README.md |

### Comment 6 — `@github-actions[bot]` on `2026-07-05T13:47:57Z`

<img src="https://octodex.github.com/images/Professortocat_v2.png" align="right" height="100px" />

🎉🎉🎉  Nice work! Everything is perfect! 🎉🎉🎉   
Preparing content for step 3! One moment... 🤓

### Comment 7 — `@github-actions[bot]` on `2026-07-05T13:47:57Z`

## Step 3: Create an issue and pull request to improve project management processes

In this step, you will practice iterative process improvement by:

1. Creating a GitHub issue using an issue template to document needed improvements to personas/roles in project management processes
2. Using GitHub Copilot's Copilot Cloud Agent to automatically create a pull request that implements these improvements

This demonstrates a complete improvement workflow: identify gaps (issue) → implement solutions (pull request) → maintain traceability (linked in Copilot Space).

### 📖 Theory: Iterative Process Improvement

Effective process evolution follows a lightweight cycle:

- Review current documentation and execution reality
- Identify gaps, ambiguities, or missing personas/roles
- Record the need as a structured issue (problem statement + rationale)
- Design and implement improvements (docs, templates, checklists) in a PR
- Communicate changes via clear descriptions and linked artifacts
- Measure adoption and revisit as new insights emerge

> [!IMPORTANT]
> If you are using a Copilot free plan or are concerned with impacting premium usage quotas, use a **0x** model or **Auto** if available. These models do not consume premium request units. For more information, see [GitHub Copilot plans](https://docs.github.com/en/copilot/get-started/plans#comparing-copilot-plans) and [Copilot Requests](https://docs.github.com/en/copilot/concepts/billing/copilot-requests).

### ⌨️ Activity: Attach an issue template and create an issue for process improvements

   <img width="50%" alt="copilot-spaces-yours" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/copilot-spaces-yours.png?raw=true" />

1. Add your files from the repository to the conversation by clicking on <img width="5%" alt="add-files-plus" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/add-files-plus.png?raw=true" /> and selecting the option to add **Files**:

   <img width="50%" alt="copilot-spaces-chat-plus" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/copilot-spaces-chat-plus.png?raw=true" />
   <img width="30%" alt="add-files" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/add-files.png?raw=true" />

1. Select your repository or copy and paste the repository name in the search bar to find it:

   > ```text
   > premwizard/skills-scale-institutional-knowledge-using-copilot-spaces
   > ```

   <img width="40%" alt="add-sources-repository" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/add-sources-repository.png?raw=true" />

1. Select the issue template to this new Copilot Space conversation.

   `.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml`

     <img width="30%" alt="add-issue-template" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/add-issue-template.png?raw=true" />

1. Start a new conversation in the Copilot Space and use the following prompt to create an issue that identifies gaps in the project management processes documentation related to personas/roles and outlines needed improvements. Make sure to reference the attached issue template in your prompt.

   <img width="40%" alt="copilot-spaces-chat" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/copilot-spaces-chat.png?raw=true" />

  > ![Static Badge](https://img.shields.io/badge/-Prompt-text?style=social&logo=github%20copilot)
  >
  > ```prompt
  > Use the attached issue template
  > - Identify potential new personas/roles that could be added to the project management processes documentation
  >   to enhance clarity and accountability.
  > - Create an issue titled "Adding more personas and roles to the project management processes"
  >    that outlines the need to expand the defined roles and responsibilities in the project management documentation.
  > - Make sure the new roles/personas have descriptions of their responsibilities and how they interact with existing roles.
  > - The issue should detail why this is important, potential personas to add, and how it will improve project outcomes.
  > - add to the process document `docs/octoacme-roles-and-personas.md`
  > ```

   <details>
   <summary> 📷 Show screenshot of the issue draft</summary>

   <img width="50%" alt="personas-roles-issue-draft" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/personas-roles-issue-draft.png?raw=true" />

   </details>
   You can copy or open the link in a new tab to see the newly created issue

   <details>
   <summary> 📷 Show screenshot of the created issue</summary>

   <img width="50%" alt="personas-roles-issue-created" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/personas-roles-issue-created.png?raw=true" />

   </details>

### ⌨️ Activity: Attach an issue and create a Pull Request

_Use the following prompt in the current Copilot Space conversation:_

In the same Copilot Space conversation do the following:

1. In this activity we will attach the issue you created in the previous activity
2. This will assign the issue to the Copilot Cloud Agent to create a pull request with an update to our personas/roles document in the `docs/` folder
3. Copy and paste the URL for the issue that we created in the previous activity.

> [!NOTE]
> Make sure the issue below matches the issue you want to attach
> Hit **\<SHIFT\> + \<ENTER\>** so you don't start Copilot working on the conversation

   In case the issue is not attached properly, you can also type the issue reference in the conversation:

   Check issues list: [https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/issues](https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/issues)

   ```text
   @premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/issues/#
   ```

   (Example: if your issue is #4, type `@premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/issues/4`)

   <img width="40%" alt="repository-issue-pr-creation" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/repository-issue-pr-creation-step3.png?raw=true" />

   > ![Static Badge](https://img.shields.io/badge/-Prompt-text?style=social&logo=github%20copilot)
   >
   > ```prompt
   > - Create a pull request that implements process improvements
   >   based on the analysis we did earlier.
   > - The improvements should address gaps or inefficiencies identified in the project management documentation.
   > - The pull request should include updates to existing docs or new templates/checklists as needed.
   > - All documents should be in the `docs/` folder
   > - Add this pull request to the attached issue.
   > - Add premwizard as a reviewer for this pull request
   > ```

> [!NOTE]
> If an issue or pull request is not created, click the **Retry** button shown below

<img width="215" alt="Retry button to regenerate an issue or pull request in Copilot Space" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/retry-copilot-space.png?raw=true" />

4. **Allow the Copilot Cloud Agent**: When prompted, select **Allow** to let the Copilot Cloud Agent work on your repository

   <img width="100%" alt="copilot-cloud-agent-allow" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/copilot-cloud-agent-allow.png?raw=true" />

5. **Monitor progress**: You should receive a notification that the Copilot Cloud Agent is working on your pull request.

   There are two ways you can check the status of the Copilot Cloud Agent working on your pull request

   #### Option 1: Check Pull Requests in your repository

   Go to your repository and click **Pull requests** and select the pull request to see the progress:

      <img width="70%" alt="pull-requests" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/pull-requests.png?raw=true" />

   #### Option 2: Check Agent Sessions in your Copilot Space on the left side under Agent sessions

   You can track the progress of the Copilot Cloud Agent and view details on the left side under **Agent sessions**. Click on the session to see details about the tasks being performed by the agent.

      <img width="40%" alt="agent-session" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/agent-sessions-2.png?raw=true" />

   You can get to the pull request that the agent is working on by clicking the link in the session details at the bottom where it says **View pull request**.

      <img width="40%" alt="view-pull-request" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/view-pull-request.png?raw=true" />

6. **Check open pull requests**: We can check pull request status from our **Copilot Space** as well.

   > ![Static Badge](https://img.shields.io/badge/-Prompt-text?style=social&logo=github%20copilot)
   >
   > ```prompt
   > check open pull requests
   > ```

   <img width="40%" alt="check-open-prs" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/check-open-prs-3.png?raw=true" />

> [!NOTE]
> The Copilot Cloud Agent typically takes 5-15 minutes to complete the work. If you want to track the work that the Copilot Cloud Agent is doing from within the pull request, click **View session** <img width="10%" alt="view-session" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/view-session.png?raw=true" /> to watch the progress if desired.

7. **Review and merge**: Once the pull request is ready:

   a. **Submit review**: Leave a comment (optional), click **Approve**, then **Submit review**

      <img width="70%" alt="add-review" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/add-review.png?raw=true" />

      <img width="50%" alt="submit-review" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/submit-review.png?raw=true" />

   b. **Merge**: Select **Ready for review**, then **Merge pull request** and **Confirm merge**

      <img width="50%" alt="ready-for-review" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/ready-for-review.png?raw=true" />
      <img width="50%" alt="merge-pull-request" src="https://github.com/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces/blob/main/.github/images/merge-pull-request.png?raw=true" />

<details>
<summary>Having trouble? 🤷</summary>

- Focus on the most impactful improvements identified in your analysis
- Consider adding templates, checklists, or clarifying existing processes
- Common improvements include: role clarification, communication protocols, decision-making frameworks
- Even small improvements like adding examples or clarifying steps can be valuable

</details>

### Comment 8 — `@github-actions[bot]` on `2026-07-05T13:47:58Z`

<img src="https://octodex.github.com/images/supportcat.png" align="right" height="100px" />

Please, follow the steps above.  
I'll watch your progress in the background to provide feedback. 🧐

### Comment 9 — `@github-actions[bot]` on `2026-07-05T13:57:50Z`

<img src="https://octodex.github.com/images/Professortocat_v2.png" align="right" height="100px" />

🎉🎉🎉  Nice work! Everything is perfect! 🎉🎉🎉   
Now, let's do a quick review!

### Comment 10 — `@github-actions[bot]` on `2026-07-05T13:57:50Z`

## Review

_Congratulations, you've completed this exercise and learned a lot about scale institutional knowledge using GitHub Copilot Spaces!_

<img src="https://octodex.github.com/images/jetpacktocat.png" alt="celebrate" width=200 align=right>

Here's a recap of your accomplishments:

- **Set up a Copilot Space project management hub** by adding a repository as a source to Copilot Spaces
- **Summarize OctoAcme project management processes** by exploring and summarizing project management documentation
- **Create an issue using Copilot Spaces** to add a README for project management docs
- **Implemented improvements** by updating and adding new documentation based on your analysis
- **Experienced the full cycle** of scaling knowledge : capture, analyze, share, and  improve

You've successfully used GitHub Copilot Spaces to transform tribal knowledge into accessible, improvable documentation that your entire team can benefit from. This approach scales beyond project management to any domain where knowledge needs to be captured and shared effectively.

### What's next?

- **Scale the approach**: Apply this pattern to other areas where your team has tribal knowledge
- **Learn more about Copilot Spaces**: [GitHub Copilot Spaces Documentation](https://docs.github.com/en/copilot/how-tos/provide-context/use-copilot-spaces/)
- **Share with your team**: Introduce this workflow to help scale institutional knowledge across your organization

Take another GitHub Skills exercise on [GitHub Learn](https://learn.github.com/skills):

- [Create applications with the Copilot CLI](https://github.com/skills/create-applications-with-the-copilot-cli) - Learn how to use the Copilot CLI to build applications with natural language prompts.
- [Integrate MCP with Copilot](https://github.com/skills/integrate-mcp-with-copilot) - Learn how to extend Copilot with Model Context Protocol. You will learn about MCP tools which can also be used in chat modes and prompts!
- [Modernize Legacy Code](https://github.com/skills/modernize-your-legacy-code-with-github-copilot) - Use Copilot to help refactor and improve existing codebases.
- [Build Applications with Copilot agent mode](https://github.com/skills/build-applications-w-copilot-agent-mode) - Explore building applications using the Copilot Agent mode for enhanced interactivity.

### Key Takeaways

- Copilot Spaces can serve as powerful knowledge management platforms
- Copilot Spaces can be used for non-developers to create issues and contribute to repositories
- Capturing and documenting tribal knowledge is essential for team success
- Regular analysis and improvement of processes leads to better team outcomes
- Documentation becomes more valuable when it's easily accessible and continuously improved

### Comment 11 — `@github-actions[bot]` on `2026-07-05T13:58:00Z`

<img src=https://octodex.github.com/images/welcometocat.png align=left height=150px />

Congratulations @premwizard! You finished the exercise! 🎉🎉🎉

We've updated the repository with a couple changes to highlight your success!

Return to the [repository home](/premwizard/skills-scale-institutional-knowledge-using-copilot-spaces) page to see your progress!
