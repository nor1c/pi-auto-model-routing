# pi-auto-router

A Pi package extension that routes each new user task to a configured model based on difficulty.

## Install from Git

After pushing this repository to GitHub:

```text
pi install git:github.com/<owner>/pi-auto-router
```

The package is not registered in Pi's built-in extension directory. Pi discovers the extension from this package's `pi.extensions` manifest.

## Use

1. Select the virtual model from Pi's normal model picker:

   ```text
   /model
   ```

2. Choose `auto-router/auto`.
3. Configure the classifier and the three routes:

   ```text
   /auto-router-config
   ```

Type a provider, model ID, or display name in any model picker to filter the list immediately. Search is fuzzy and ignores case. Press Enter to select a match or Escape to cancel. In RPC mode, enter a search query before choosing from the matching models.

The picker uses the same available chat-model catalog exposed by Pi's `/model` command, including its scoped model selection. The extension does not maintain a second model list and never stores credentials.

After configuration, a fresh Pi session or `/new` automatically activates the configured classifier (model selector), including its configured thinking level. On the first task, the extension switches to `auto-router/auto`, classifies the task, and dispatches it to the appropriate task model. Existing sessions keep their model when resumed. Selecting another model manually before the first task cancels the automatic handoff for that session.

## Live report

A panel above the editor shows the selection as it happens:

```text
Auto-router: selected
Selector: provider/classifier-model
Difficulty: hard
Task model: provider/task-model [high]
```

While classification runs, the panel shows `selecting` with the selector model and a pending task model. If classification fails or a route is unavailable, it shows `fallback` and explains the reason. When the fallback route differs from the assessed difficulty, both are displayed. Tool continuations and retries retain the selected model and report without reclassifying the task.

Toggle the panel and footer status with `/auto-router-config set show-status on|off`.

## Commands

```text
/auto-router-config
/auto-router-config show
/auto-router-config set classifier provider/model [thinking-level]
/auto-router-config set easy provider/model [thinking-level]
/auto-router-config set medium provider/model [thinking-level]
/auto-router-config set hard provider/model [thinking-level]
/auto-router-config set fallback easy|medium|hard
/auto-router-config set show-status on|off
/auto-router-config reset
```

Examples:

```text
/auto-router-config set classifier deepseek/deepseek-v4.1-flash
/auto-router-config set easy deepseek/deepseek-v4.1-flash off
/auto-router-config set medium openai-codex/gpt-6.2-sol medium
/auto-router-config set hard anthropic/opus-5.5 high
```

## Configuration ownership

Personal routing choices are stored in `.auto-router.config.json` in the package directory. That file is ignored by Git so personal routing choices are not committed. Pi records model changes and routing state through its normal session APIs. The extension does not modify Pi's `settings.json`, `models.json`, or `auth.json`, and the report does not store task text or credentials.
