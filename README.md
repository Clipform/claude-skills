# Clipform Claude Skills

**Build forms people actually finish - just ask your agent.**

Claude skills and a Claude Code plugin for exit surveys, video testimonials, quizzes, one-way video interviews and more. They follow the open Agent Skills format, so they also work in Cursor and any agent that reads `SKILL.md`.

Skills that know how a good exit survey, testimonial request or quiz is put together, and why. Every rule comes from research we cite in our guides. The Clipform connector then builds the form, gives you a link to share and reads back what people said. Respondents answer on their phone by video, voice or text, with no app to install.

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

## Install

- **Claude Code:** `/plugin marketplace add Clipform/claude-skills`, then `/plugin install clipform@clipform`
- **Cursor:** add this repo as a plugin.
- **Claude or ChatGPT:** add Clipform from the [Claude directory](https://claude.ai/directory/clipform) or the [ChatGPT app directory](https://chatgpt.com/plugins/plugin_asdk_app_6a43bf2f9c408191848ba04d13a3b40d). The skills also work on their own: copy a `skills/<name>` folder into any agent that reads `SKILL.md`.

Sign in with a free Clipform account the first time you build something.

[Docs](https://www.clipform.io/docs) · [clipform.io](https://www.clipform.io)
