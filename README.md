<p align="center">
  <img src="https://www.clipform.io/logo.svg" alt="" width="56">
</p>

<h1 align="center">Clipform Claude Skills</h1>

<p align="center">
  <b>Build forms people actually finish - just ask your agent.</b>
</p>

<p align="center">
  Research-backed skills for exit surveys, video testimonials, quizzes, one-way video interviews and more.<br>
  For Claude Code, Claude, Codex, ChatGPT, Cursor and any agent that reads <code>SKILL.md</code>.
</p>

<p align="center">
  <a href="#install"><img src="https://img.shields.io/badge/Claude_Code-plugin-D97757" alt="Claude Code plugin"></a>
  <a href="https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview"><img src="https://img.shields.io/badge/Agent_Skills-open_format-222222" alt="Agent Skills format"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-3B82F6" alt="MIT license"></a>
</p>

Each skill knows how a good exit survey, testimonial request or quiz is put together, and why. Every rule comes with the research behind it. The Clipform connector then builds the form, gives you a link to share and reads back what people said. Respondents answer on their phone by video, voice or text, with no app to install.

## Skills

| Skill | Ask for... | The research behind it |
|---|---|---|
| [exit-survey](skills/exit-survey/SKILL.md) | An exit survey that finds out why people really leave | [Exit survey questions](https://www.clipform.io/blog/exit-survey-questions/) |
| [video-testimonials](skills/video-testimonials/SKILL.md) | Customers telling their story on camera | [How to collect video testimonials](https://www.clipform.io/blog/collect-video-testimonials/) |
| [ai-quiz-maker](skills/ai-quiz-maker/SKILL.md) | A knowledge quiz, or a lead quiz that sorts people into a result | [AI quiz maker](https://www.clipform.io/blog/ai-quiz-maker/) |
| [one-way-video-interviews](skills/one-way-video-interviews/SKILL.md) | Screening candidates or collecting audition tapes | [Async video interviews](https://www.clipform.io/blog/async-video-interview/) |
| [customer-feedback](skills/customer-feedback/SKILL.md) | Feedback after a purchase or an event | [Customer feedback forms](https://www.clipform.io/blog/customer-feedback-form/) |
| [suggestion-box](skills/suggestion-box/SKILL.md) | An anonymous suggestion box people trust | [Suggestion box ideas](https://www.clipform.io/blog/suggestion-box-ideas/) |
| [video-guest-book](skills/video-guest-book/SKILL.md) | Video messages from wedding or party guests | [Video guest book](https://www.clipform.io/blog/video-guest-book/) |

## Try asking

- "Why are my people quitting? Set up an exit survey for leavers."
- "I need video testimonials from my happy customers for the homepage."
- "Make me a lead quiz that tells people which of my three plans fits them."
- "I need to screen 200 applicants for a sales role without booking calls."
- "How do I find out what nearly stopped people buying?"
- "Set up an anonymous suggestion box for my team."
- "I want a video guest book with a QR code for our wedding tables."

## Install

**Claude Code** - all 7 skills plus the Clipform connector. Open the plugin menu, add the `Clipform/claude-skills` marketplace and install the `clipform` plugin.

**Any agent** - Codex, Cursor, Gemini CLI, Claude Code and more: add `Clipform/claude-skills` with the open [skills CLI](https://skills.sh).

**Cursor** - add this repo as a plugin.

**Codex** - download this repo and copy the folders inside `skills` into your Codex skills folder, for you or for one project ([Codex skills](https://developers.openai.com/codex/skills)).

**Claude and ChatGPT** - zip a skill's folder (for example `skills/exit-survey`) and upload it: [skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude), [skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt). Then add the Clipform connector so your agent can build the form:

<p align="center">
  <a href="https://claude.ai/directory/clipform"><img src="https://www.clipform.io/images/readme/add-to-claude.png" alt="Add to Claude" height="56"></a>
  <a href="https://chatgpt.com/plugins/plugin_asdk_app_6a43bf2f9c408191848ba04d13a3b40d"><img src="https://www.clipform.io/images/readme/get-it-in-chatgpt.png" alt="Get it in ChatGPT" height="56"></a>
</p>

In any other MCP client, connect `https://mcp.clipform.io/forms` ([setup](https://www.clipform.io/docs/api/mcp/)). Sign in with a free Clipform account the first time you build something.

## What the connector can do

The plugin brings the Clipform connector. As well as reading your forms and responses, its tools can change things in your Clipform account:

- **Publish** - make a form live at its share link, or take it offline. Edits reach respondents only once the form is published again.
- **Change** - edit forms, questions, branching, media and look; set up share links, link variables and website embeds; add or remove a custom domain.
- **Delete** - delete a form (it goes to the trash and can be restored from the dashboard), a question, a question's media, an embed or a share link.
- **Payments** - add a payment step to a form, which charges respondents through the payment account you connected in Clipform.
- **Generate media** - make narration and render videos for questions, which uses your plan's allowance.

## What your respondents see

<p align="center">
  <img src="https://www.clipform.io/images/readme/phones.png" alt="Three live Clipform forms on a phone: a video review request, a quiz with answers over a map, and a question that can be answered by typing, audio or video" width="720">
</p>

## Inside each skill

- **When to use it** - in the words people actually type, and when another skill fits better.
- **Rules, and why** - seven rules, each with its reason and a cited source.
- **Build it with Clipform** - the steps your agent follows to build, share and read back the form.

<p align="center">
  <a href="https://www.clipform.io/templates/">Templates</a> · <a href="https://www.clipform.io/docs/api/mcp/">Docs</a> · <a href="https://www.clipform.io">clipform.io</a>
</p>
