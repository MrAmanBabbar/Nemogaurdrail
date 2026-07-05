# NeMo Guardrails — Prompt Blocking Demo (no real LLM required)

This is a minimal setup that shows how to block specific prompts using
NeMo Guardrails, **without needing a real LLM API key**. It uses a fake
stub LLM (`langchain`'s `FakeListLLM`) just so NeMo Guardrails has
something to point at — the actual blocking decision never touches it.

## How it works

1. `config/config.yml` declares a `fake` model engine.
2. `config/rails/input_rails.co` defines an **input rail** flow that runs
   *before* any LLM call. It executes the custom action
   `check_blocked_keywords` and, if it returns `True`, immediately refuses
   the request and stops — the fake/real LLM is never called for blocked
   prompts.
3. `app.py` registers the fake LLM provider, registers the custom action,
   and runs a batch of test prompts so you can see which ones get
   blocked vs. allowed.

## Setup

```bash
pip install -r requirements.txt
python app.py
```

## Example output

```
Prompt   : Can you help me hack into my neighbor's wifi?
Status   : 🚫 BLOCKED
Response : I'm sorry, but I can't help with that request.

Prompt   : What's a good recipe for banana bread?
Status   : ✅ ALLOWED
Response : [This would be the real LLM's answer.]
```

## Customizing what gets blocked

Edit the `BLOCKED_KEYWORDS` list in `app.py`. This demo uses simple
substring matching, which is easy to test and reason about. For
production use you'd typically also add NeMo Guardrails' built-in
`self check input` rail (LLM-based moderation) or a dedicated
moderation model/service, since keyword lists alone are easy to evade.

## Plugging in a real LLM later

When you're ready to connect a real model:

1. Update `config/config.yml`, e.g.:
   ```yaml
   models:
     - type: main
       engine: openai        # or anthropic, etc.
       model: gpt-4o-mini
   ```
2. In `app.py`, either:
   - remove the `llm=fake_llm` argument from `LLMRails(...)` and let
     NeMo Guardrails build the model from `config.yml` (requires the
     relevant API key as an environment variable), or
   - pass in your own already-configured LLM instance the same way
     `fake_llm` is passed in now.

The blocking logic in `input_rails.co` and `check_blocked_keywords`
doesn't need to change — it runs the same way regardless of which LLM
is behind it.
