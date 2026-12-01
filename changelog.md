# Changelog

## 2026-12-01 - v0.14.0

- Add new subcommands
    - `agent` - Run an agentic loop with tool use
    - `run` - Generate a shell command and confirm before executing it
    - `models` - List all models offered by every supported provider
    - `imgedit` - Edit images (plus `--background` flag for `image` and `imgedit`)
    - `video` - Generate videos
    - `music` - Generate music with Google Lyria
    - `embed` - Convert text into an embedding vector
    - `smart` - Shortcut for the most capable Claude model
    - `noul`, `choice`, `score`, `box`, `jev` - Ask TypeSafe's Jev questions
      about text and images
- Add new providers
    - Mistral (default: Mistral Large 4)
    - Black Forest Labs (FLUX image and video models)
    - TypeSafe (Jev)
    - Apple's on-device model via apfel
      (used by `local` if Ollama isn't running on macOS)
- Route OpenAI and Anthropic prompts through Codex and Claude Code subscriptions
- Add `preferred_provider` config to use one provider's models where possible
- Allow overriding the default model of each shortcut via config
- Fall back to the next default model if a provider fails
- Stream responses with live markdown rendering
- Support JSON schema outputs for Anthropic models
- Offer an AI fix when a command fails
- Add OCR text extraction for image files
- Select task models via `-m` instead of provider-specific commands
  (replaces `google-image` and `google-ocr`)
- Update default models
    - Claude Fable 5.2, Opus 5.5, Sonnet 5.5, and Haiku 5.5
    - GPT-6.2 Astra, GPT-6.2 Sol, GPT-6.1 Terra, and GPT-6 Luna
      (new `gpt6`, `gpt6m`, `gpt6n` shortcuts; `gpt5*` use GPT-5.6)
    - GPT Image 2.6 and GPT-Transcribe
    - Gemini 4 Carbon and Neon, Gemini 3.8 Flash, Gemini 3.8 Flash TTS,
      and Gemini Omni 1.2 Flash
    - Grok 4.7, Grok Imagine image and video models
    - DeepSeek V4 Pro and DeepSeek Flash
    - Cerebras gpt-oss-120b as default fast model
    - Gemma 4 as default Ollama model
- Remove deprecated and retired models
  (OpenAI o1, o3, o4-mini, and older GPT models, Perplexity Sonar Reasoning,
  old Groq and xAI models)


## 2026-01-28 - v0.13.0

- Add new subcommands
    - `photo` - Generate photorealistic images
    - `short` - Provide a compact and focused answer
    - `say` - Convert text to speech using OpenAI's TTS model
    - `config` - Show currently applied settings
    - `query` - Query SQLite databases
    - `edit` - Edit prompt with your default editor
    - `commit` - Intelligently commit modified files based on current changes
- Add Google OCR feature powered by Gemini 3 Pro Preview
- Add Google Gemini image generation support
- Use prompt-based descriptive filenames for generated images
- Add configurable base URL support for all providers
- Add support for new models
    - GPT-5.1 models
    - GPT-5 Codex model
    - GPT Image 1.5 (new default for image generation)
    - Claude Opus 4.5
    - Gemini 3 preview models
    - Grok 2 Image
    - Perplexity and its Sonar models
    - Groq Qwen and DeepSeek
- Upgrade Claude default models to latest versions
- Show execution time in seconds instead of ms when > 10 seconds


## 2025-08-15 - v0.12.0

- Add new subcommands
    - `image` - Generate an image using GPT-5
    - `transcribe` - Transcribe text from an audio file using GPT-4o Transcribe
    - `rewrite` - Rewrite text with improved clarity and style
    - `jq` - Get help on using [jq](https://jqlang.org)
    - `svg` - Generate an SVG image from a text prompt
- Add support for new GPT-5 models
- Add support for latest xAI models
- Update default models
- `reply` command: Improve prompt
- `rename` command: Support renaming several files and fix timestamp handling


## 2025-06-02 - v0.11.0

- Add new subcommands
    - `fast` - Shortcut for `groq gemma2-9b-it`
    - `local` - Shortcut for `ollama llama3.2`
    - `value` - Return only the value/answer without explanations
    - `reply` - Generate a reply to a conversation passed via stdin
    - `docker` - Use Docker development as the prompt context
    - `git` - Use Git development as the prompt context
    - `nix` - Use Nix development as the prompt context
- Add support for new OpenAI models
- Use v4 as the default models for Claude
- Add support for Google's Gemini models
    and use Gemma 2 as the default `gemma` model


## 2025-02-18 - v0.10.0

- Add support for [DeepSeek](https://deepseek.com)
- Add support for [Cerebras](https://cerebras.ai)
- Add support for [xAI's Grok](https://x.ai/grok)
- Don't read stdin for commands which don't support it
- Don't move file to current directory when renaming in another directory
- Add subcommands for Typst (`ty`) and LilyPond (`ly`)
- Display used subcommand in status line
- Update Ollama default models
- Add `--json-schema` CLI flag
- `rename`: Always use a lowercase `t` for timestamp and improve prompt


## 2024-12-08 - v0.8.0

- New sub-command `ocr` to extract text from images
- New sub-command `rename` to rename files based on their content
- Sub-commands with a programming language as the prompt context
- New sub-command `changelog` to generate a changelog from git commits
- Always use the latest versions of Anthropic's 3.5 models
- Update default Llama versions


## 2024-07-21 - v0.7.0

- Flag `--json` to activate JSON output mode
- Flag `--raw` to print the raw LLM response without any metadata
- More aliases for Anthropic, use new versions as default models
- CLI output shows resolved model id instead of the used alias
- More aliases for OpenAI models


## 2024-04-30 - v0.6.0

- Support for all Groq and Ollama models
- Groq Llama3 is the new default model
- List aliases in Ollama help text


## 2024-04-14 - v0.5.0

- Support adding text to the prompt via stdin
- Support local Ollama server
- Examples to help output


## 2024-04-13 - v0.4.0

- Support for Anthropic's Claude models
- Support running several models at once with cai all
- Syntax highlight the output as markdown with
    [bat](https://github.com/sharkdp/bat)


## 2024-03-31 - v0.3.0

- Support for sub-commands to specify the API provider
- Set up proper CLI args handling powered by [clap.rs](https://clap.rs/)


## 2024-03-29 - 0.2.0

- Try to load API keys first from `secrets.yaml` and then from env variables


## 2024-03-28 - 0.1.0

* Initial release
