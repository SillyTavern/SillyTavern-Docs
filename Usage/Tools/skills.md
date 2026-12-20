---
order: 90
icon: book
route: /usage/tools/skills/
templating: false
---

# Skills

A skill is a folder with instructions for a certain kind of task, for example how to write a campaign journal. It can also have more texts, templates and scripts. SillyTavern supports the open [Agent Skills](https://agentskills.io/) format, so skills made for other AI apps work here too.

The model sees the name and the description of each skill. When one fits your request, it loads the instructions. From then on the skill is **in use** in this chat.

## Add a skill

1. Click **Add skill**.
2. Enter where it is, or click **Upload file**:
    * A GitHub repository or a folder in it, for example `https://github.com/anthropics/skills`
    * A website that offers skills
    * A ZIP, `.skill` or `.tar.gz` file, or a single `SKILL.md`
    * The full path of a folder on the computer that runs SillyTavern. Only admins can do this. Nothing is copied, so you can edit the skill there.

    Or click **Create new**, see [Write your own skill](#write-your-own-skill).
3. Click **Find skills**, pick the ones you want and click **Add**.
4. If they are from GitHub, a website or a file, SillyTavern shows you the source and asks whether you allow them. It asks only once, not again when you update.

A skill you add this way is **Always on**. You can also put a folder with a `SKILL.md` into `data/<user-handle>/skills`. Skills in local folders and skills of extensions are on right away, without a question.

!!!warning
A skill tells the model what to do, so read it before you use it. Click **View** to see the instructions and all files. The **Requested tools** of a skill are only information. They never allow anything.
!!!

## Use a skill

The model picks skills by itself. To use one right away, open it in the Tools menu and click **Use in this chat**, or write `/skill campaign-journal`. This also works with models that do not support tools, and with Text Completion.

A skill in use stays in the prompt of this chat, even if you swipe or delete the message that loaded it. The top of the menu shows how many tokens it needs. **Stop using** takes it out again. If you turn a skill **Off**, it is off everywhere, also in chats that use it.

Skills from GitHub and from websites have an **Update** button. If the new version is worse, click **Restore previous version**.

## Write your own skill

You can write a skill in a few minutes. This one writes a journal of your adventure.

1. Click **Add skill**, then **Create new**.
2. Enter the **Name**: `campaign-journal`
3. Enter the **Description**: *Writes journal entries about the story so far. Use it when the user asks for a journal, a recap or a summary of the adventure.*
4. Enter the **Instructions**: *Write from the view of the user's character, in the past tense. Only write what happened in the chat. Keep it under 200 words.*
5. Click **Save**. The skill is in the list and **Always on**.
6. Ask in a chat: *Write a journal entry about today.*

![The skill in the Tools menu](/static/tools/skill.png)

To change it later, open it in the Tools menu and click **Edit**. Skills from GitHub and websites cannot be edited there, because the next update would replace your changes.

Some tips:

* **The description decides.** It is all that the model sees until it loads the skill. Write what the skill does, and when to use it.
* **The name** has only lowercase letters, digits and single hyphens, and at most 64 characters.
* **Keep the instructions short.** They stay in the prompt while the skill is in use. Put long texts into [other files](#a-skill-with-more-files) and say when to read them.
* Macros like `{{user}}` are not replaced in a skill, because they are often part of an example or a template.
* **Skill or World Info?** [World Info](/Usage/worldinfo.md) adds facts when a keyword appears in the chat. A skill tells the model how to do a task, and the model or you decide when to use it.

### A skill with more files

A skill is only a folder with a text file. Create the folder yourself if the skill needs templates, long texts or scripts, or if you want to share it.

1. Create the folder `campaign-journal`.
2. Put a file with the name `SKILL.md` into it:

    ```md SKILL.md
    ---
    name: campaign-journal
    description: Writes journal entries about the story so far. Use it when the user asks for a journal, a recap or a summary of the adventure.
    ---

    # Campaign journal

    1. Write from the view of the user's character, in the past tense.
    2. Use the headings from `template.md`.
    3. Only write what happened in the chat. If something is unclear, ask.
    4. Keep it under 200 words.
    ```

3. Put the other files next to it. Here it is `template.md`:

    ```md template.md
    ## Where we are
    ## What happened
    ## Who we met
    ## Open questions
    ```

4. Move the folder into `data/<user-handle>/skills` and open the Tools menu. You can also pack the folder as a ZIP file and upload it with **Add skill**.

You can edit the files any time. The next message uses the newest text. If the files change while the model is writing a reply, it has to check the new instructions before it can read other files of the skill or run its scripts.

## Scripts of skills

Some skills have scripts, for example to create a document. SillyTavern does not run them unless you set [`skills.allowScripts`](/Administration/config-yaml.md#skills-configuration) to `true` in `config.yaml` and restart. Only admins can run scripts.

Then the skill shows two more rules, which both ask first:

* **Run skill scripts** is for the scripts that came with the skill.
* **Run code written by the model** is for code that the model writes itself while it follows the skill.

The question shows you everything that would run: the script, its arguments, the files that are written first with their full text, and the names of the files in the chat that the script can read.

**Always allow** is for the skill as it is now. When its files change, for example with an update, its scripts ask again.

Files that a script makes appear in the message. Images are shown, other files can be downloaded. Scripts can also read the files that you attached in this chat. A script is stopped after 5 minutes.

Python, JavaScript, Bash, PowerShell and Ruby work if they are installed on the computer that runs SillyTavern. SillyTavern does not install them, and it does not install packages that a script needs. The official Docker image only has JavaScript and simple shell scripts (`sh`), no Python and no Bash.

!!!danger
This is not a sandbox. Scripts have the same rights as SillyTavern. They can read, change and delete files and use the internet. Only allow scripts of people you trust.
!!!

## If something does not work

| What you see | What to do |
|--------------|------------|
| A skill is **not available** | Open it to see the reason. Often its `SKILL.md` has no description. |
| The model does not use a skill | Ask for it directly, or write `/skill` and its name. If it is your own skill, say more clearly in its description when to use it. |
| A script does not run | Scripts are off by default, see [Scripts of skills](#scripts-of-skills). Only admins can run them, and the language has to be installed on the computer that runs SillyTavern. |
