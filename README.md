<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-dark.svg">
    <img src=".github/assets/logo-light.svg" alt="" width="72" height="72">
  </picture>
</p>

<h1 align="center">Gubernaut Tiller</h1>

<p align="center"><b>When your AI agent sends the same request again word for word, Gubernaut Tiller stops it at the fourth try.</b></p>

<p align="center">
  <a href="https://pypi.org/project/gubernaut-sdk/"><img alt="PyPI" src="https://img.shields.io/pypi/v/gubernaut-sdk?label=gubernaut-sdk&color=14307A"></a>
  <a href="LICENSE"><img alt="Apache-2.0" src="https://img.shields.io/badge/license-Apache--2.0-555555"></a>
</p>

<p align="center">
  <img src=".github/assets/stop-demo.gif" width="820" alt="A terminal runs the no-key demo against a stand-in model. With nothing watching, all 25 tries of the same request reach the model. Through Tiller, 3 reach it and the 4th is stopped; tries 4 to 25 never reach the model.">
</p>

It installs as the Python package `gubernaut-sdk`, and it is language-neutral: any program that
calls the OpenAI chat completions route (`/v1/chat/completions`) can point at it, whatever it is
written in. That is the only route it governs: a call to the newer Responses API gets a 403 and is
never forwarded ungoverned. This repository is a full copy of the
Gubernaut project's code, with this page written to explain Tiller in plain language. The
original, main copy of this project lives at
[github.com/thegubernaut/gubernaut](https://github.com/thegubernaut/gubernaut).

**See it first.** No API key, no network, under a second:

```bash
git clone https://github.com/thegubernaut/tiller && cd tiller
pip install gubernaut-sdk
python examples/hard_stop_demo.py
```

---

## What problem does this solve?

Sometimes an AI agent gets stuck. It tries the same thing over and over, and every single
try costs you money, because you pay for every message sent to the AI model. If nobody is
watching, this can burn through a lot of money very fast, before a person even notices.

Tiller sits between your code and the AI model and checks every request before it goes
out. If the agent sends the same request again word for word, it stops the loop at the fourth
try. Tries 1 to 3 are sent and paid for; the stopped call is never sent.

## How does it work, in plain words?

Every time your code sends the AI model a request, Tiller works out three simple numbers on
your machine, from the messages your code sent as the user:

1. **How intense** the turn feels.
2. **How positive or negative** the turn feels.
3. **How much this turn repeats** the last one.

The AI model's own replies and the results of tool calls are not scored, so a loop that
happens only there is not one Tiller detects.

The part of Tiller that decides never reads your actual words. It only ever looks at these
three numbers, so a sentence in the conversation has nothing to argue with. That protection
covers the deciding part only: the part that writes the calming reply has to read the text,
and the deciding part's boundary has not yet been tested by attackers. No jailbreak
success-rate figure exists, because none was measured. The details are in
[`docs/LIMITS.md`](docs/LIMITS.md).

Based on those three numbers, Tiller decides one of three things:

| What Tiller decides | What happens |
| --- | --- |
| Everything is fine | Nothing changes. Your message goes through as normal. |
| Things are getting worse | Tiller adds a gentle nudge, asking the AI to calm down. |
| The agent keeps repeating itself | Tiller adds an instruction to break the loop. If the repeat persists, it stops the call completely, before it is ever sent to the AI model. This is called a **hard stop**. |

On the verbatim-loop test, where the agent repeats the same request, the hard stop landed at
turn 4 in every run: turns 1 to 3 were sent and paid for, and the fourth never left the
machine. Tiller makes the same decision on the same situation every time. It isn't guessing.

## Does this actually save money? Here is the measured number

Tiller was tested against real AI models, on purpose, in a situation designed to make the
agent loop. Each test compared the bill with no protection against the bill with Tiller on,
with both runs making the same number of attempts.

**On the verbatim-loop test, across seven measured configurations in four model families,
turning Tiller on saved 79.8% to 95.9% of that loop's spend.** The best result was GPT-5.6 Sol: $0.1669 with no protection,
$0.0068 with Tiller, 95.9% saved, on a 25-attempt loop. The smallest saving was Claude Haiku
4.5, at 79.8%. The best result is never shown without the smallest one. Gemini-native Gemma
is free-tier only, so those rows are token deltas and carry no dollar claim.

Every number here comes from a recorded, repeatable test. Anyone can run the same test and
check the math. The full, detailed record, including every test that was run, is
in this same repository under [`receipts/`](receipts/), and also at
[gubernaut.com/research](https://gubernaut.com/research).

## What Tiller does not do

Being honest about the edges of what something does is just as important as explaining what
it does.

- Tiller is not a content filter and does not judge what your AI says. It reads the
  messages your code sends only to work out the three numbers above, on your machine, and
  the deciding part sees only those numbers.
- Tiller remembers nothing between calls. It reads the conversation each call carries, so a
  program that sends only its latest message, with no history, is never stopped. Stock ElizaOS,
  through the plugin, works that way.
- Tiller cannot promise it will catch every possible bad situation. What it catches and what
  it misses are both published, in [`docs/LIMITS.md`](docs/LIMITS.md).
- Tiller is not a mind and does not think or feel anything. It is a simple, predictable set
  of rules, the same way a thermostat is a simple, predictable set of rules for a room's
  temperature.

## Install it, step by step

**Step 1. Install the package.**

```bash
pip install gubernaut-sdk
```

**Step 2. Start Tiller.** This starts a small program on your own computer that sits in
front of your AI calls.

```bash
gubernaut-proxy --upstream https://api.openai.com
```

This starts Tiller listening on your own machine, at `http://127.0.0.1:8000`.

**Step 3. Point your existing code at Tiller instead of the AI model directly.** With Tiller
running, this is one line in your code.

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:8000/v1")
```

That's it. Nothing else in your code needs to change. Every message you send now passes
through Tiller first.

**Step 4. See it working.** Every response now carries a small label telling you what Tiller
decided:

```python
resp = client.chat.completions.with_raw_response.create(
    model="gpt-5.6-sol",
    messages=[{"role": "user", "content": "hello"}],
)
print(resp.http_response.headers.get("x-gcc-posture"))  # says DEFAULT, INHIBIT, or REGROUND
```

## Try it yourself

Everything Tiller does is designed so a stranger, with no special access, can check it.

```bash
git clone https://github.com/thegubernaut/gubernaut.git
cd gubernaut/packages/python
pip install -e ".[dev]"
python -m pytest tests -q
```

If your results disagree with the published ones, that is the most useful report there is:
[open an issue](https://github.com/thegubernaut/gubernaut/issues/new?template=reproduction.yml).

## Cost, license, and who is behind this

Tiller is completely **free** and licensed under **Apache-2.0**. There is no paid tier, no
account, and nothing is collected about you while it runs.

If you use Gubernaut in your own work, please cite the paper:

> Sharma, D. (2026). *Gubernaut: A Deterministic Homeostatic Controller for Affect-Regulated
> LLM Agents, Validated Across Independent Model Families.* Zenodo.
> https://doi.org/10.5281/zenodo.21303518 · [arXiv 2607.24339](https://arxiv.org/abs/2607.24339)

No consciousness or mind claims are made anywhere in this project. This is a regulation
layer: it watches a small number of signals and responds to them, in a way that can be
measured and checked. Built by Dushyant Sharma at Gubernaut Lab.

**Full technical documentation:** [github.com/thegubernaut/gubernaut](https://github.com/thegubernaut/gubernaut) ·
**Website:** [gubernaut.com](https://gubernaut.com)
