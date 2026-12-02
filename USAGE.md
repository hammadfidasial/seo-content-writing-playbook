# How to use SEO Content Writing Playbook

Choose the instructions for your tool. The skill folder is [`seo-content-writing-playbook`](.agents/skills/seo-content-writing-playbook/) under `.agents/skills/` in this repository. Keep everything inside that folder together, including `SKILL.md`, `references/`, `agents/`, and `LICENSE`.

## Get the files

On the GitHub repository page, choose **Code → Download ZIP** and extract the archive. Find `.agents/skills/seo-content-writing-playbook` in the extracted folder. Your file manager may hide folders that begin with a dot. If needed, show hidden files or paste the path into the address bar. You can also clone the repository from a terminal.

```bash
git clone https://github.com/hammadfidasial/seo-content-writing-playbook.git
cd seo-content-writing-playbook
```

[GitHub source archive guide](https://docs.github.com/en/repositories/working-with-files/using-files/downloading-source-code-archives)

## Codex

1. Open the cloned repository in Codex. Codex discovers the skill in `.agents/skills/`.
2. In Codex CLI or the IDE extension, enter `/skills` to find it, or type `$` and select **SEO Content Writing Playbook**.
3. Attach the skill and write your request, along with the page or draft and any project constraints.

To add it to a different project, copy the complete folder into that project's `.agents/skills/` directory. To make it available across your local projects, copy it into `~/.agents/skills/`. The resulting path ends in `seo-content-writing-playbook/SKILL.md`. Open the target project and start a fresh session if the skill selector needs to refresh.

[OpenAI's skill discovery and invocation guide](https://learn.chatgpt.com/docs/build-skills)

## ChatGPT

1. Open **Plugins → Skills** in a workspace that supports skill uploads.
2. Select **Add → Upload from your computer**. Prepare an archive of the **skill folder** so the archive includes `SKILL.md` and its supporting files. If your uploader supports selecting the folder directly, you can select it instead.
3. Wait for the upload check. In a chat, type `@` and choose **SEO Content Writing Playbook**.
4. Enter your task and provide a draft, URL, or target query. If your workspace has no upload option, use the [portable prompt](PORTABLE-PROMPT.md).

To create a skill-only ZIP, run one of these commands from the extracted or cloned **repository root**. You can also compress the skill folder from your file manager.

**PowerShell**

```powershell
Compress-Archive -Path '.agents/skills/seo-content-writing-playbook' -DestinationPath 'seo-content-writing-playbook-skill.zip'
```

**macOS or Linux with Python 3**

```bash
python3 -c "import shutil; shutil.make_archive('seo-content-writing-playbook-skill', 'zip', '.agents/skills', 'seo-content-writing-playbook')"
```

[ChatGPT Skills installation and workspace availability](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

## Claude Code

1. Copy the complete skill folder to `.claude/skills/seo-content-writing-playbook/` in your project, or `~/.claude/skills/seo-content-writing-playbook/` for your user account.
2. In Claude Code, type `/seo-content-writing-playbook` followed by your task.
3. Include your target URL, query, audience, or content file so Claude can scope the work.

[Claude Code skill paths and commands](https://code.claude.com/docs/en/skills)

## Other assistants and manual use

Open [PORTABLE-PROMPT.md](PORTABLE-PROMPT.md), copy the prompt, and submit it with your task. You can also attach the [deliverable templates](.agents/skills/seo-content-writing-playbook/references/deliverables.md) for consistent output. This works wherever you can provide plain text, including cases where the AI cannot open the repository. When search or a live page is unavailable, paste the source text or a small export and ask the assistant to work from it.

For an agent that implements the Agent Skills specification, use its own import mechanism to install the complete folder. The folder has a `SKILL.md` manifest and local references. [Agent Skills specification](https://agentskills.io/specification)

## What to provide

| Input | Example |
| --- | --- |
| Task | Audit an existing services page or write a product comparison brief. |
| Source | A URL, pasted draft, HTML, page export, or approved Search Console data. |
| Search target | Primary query, audience, region, and language. |
| Constraints | Brand voice, page type, excluded topics, existing URL, or required sources. |
| Output | Brief, full draft, findings table, or CMS handoff. |

## Example from start to finish

**Input**

> Audit this draft for “small business workflow automation.” Audience: small business owners. The page has title “Home,” heading “Welcome,” and a contact link labelled “Click here.” Use only these facts, keep the current URL, and give me three prioritized copy fixes.

**Expected shape**

| Priority | Evidence | Proposed edit | Verify |
| --- | --- | --- | --- |
| High | Title tag says “Home.” | Draft a descriptive page title such as “Workflow Automation for Small Businesses.” | Confirm the published HTML has the intended title tag. |
| High | The H1 says “Welcome.” | Use a heading that states what the service does and who it is for. | Check the visible H1 against the page’s service and audience. |
| Medium | The link text is “Click here.” | Use “Discuss your workflow automation project.” | Confirm the link reaches the intended contact page. |

A review with a live URL can inspect headings and links directly. Add actual query-level data if you want analysis of impressions, clicks, or CTR.

## Troubleshooting and updates

- **The skill is missing from the picker.** Check the folder name and the host's skill directory. Open a new session after copying files. Use your workspace's installed skills list to confirm the upload.
- **The assistant cannot open a page.** Paste its text or HTML and specify what can be assessed from that material.
- **Keyword metrics are missing.** Supply an export or ask for a qualitative assessment using available evidence.
- **You want a new version.** Download or pull the latest source, then update the complete folder in your project or your user skills directory. For a managed ChatGPT copy, use your workspace's skill update interface.

## Reuse and customization

Fork the repository or copy the skill and adapt the instructions, examples, or deliverables for your projects. Keep the MIT copyright and license notice with distributed copies. When adapting the workflow to an organization, add its preferred inputs, brand rules, and review gates to the local copy. [MIT License](LICENSE)
