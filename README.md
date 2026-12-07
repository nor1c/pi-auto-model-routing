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

The picker uses the same available chat-model catalog exposed by Pi's `/model` command. The extension does not maintain a second model list and never stores credentials.

## Commands

```text
/auto-router-config
/auto-router-config show
/auto-router-config set classifier provider/model [thinking-level]
/auto-router-config set easy provider/model [thinking-level]
/auto-router-config set medium provider/model [thinking-level]
/auto-router-config set hard provider/model [thinking-level]
/auto-router-config set fallback easy|medium|hard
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

The extension writes only `.auto-router.config.json` in its own package directory. That file is ignored by Git so personal routing choices are not committed. The extension does not modify Pi's `settings.json`, `models.json`, `auth.json`, session files, or source code.
