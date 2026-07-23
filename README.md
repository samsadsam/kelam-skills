# Kelam Skills

Agent skills for [Kelam](https://kelam.sh) -- real AI phone calls and voice agents, pay-per-use
via [x402](https://www.x402.org) (USDC on Base). No account, no API key: your agent's wallet pays
per call.

## Install

```bash
npx skills add samsadsam/kelam-skills --all --yes
```

These skills call `call.kelam.sh` through the [agentcash](https://agentcash.dev) x402 wallet, so
install that too:

```bash
npx agentcash@latest install -y
```

Then restart your agent and ask: *"Call the dentist and book me an appointment for Tuesday."*

## Skills

| Skill | Use for | Endpoint |
|-------|---------|----------|
| [kelam-phone-calls](skills/kelam-phone-calls/) | Real outbound calls, your own voice agents, transcripts, extraction | `call.kelam.sh` |

## What is Kelam?

Kelam places **real phone calls** in the most realistic voices and lets an agent provision its own
inbound/outbound voice agents -- a fraction of what managed voice-AI platforms cost, billed to the
second in USDC. Listed on [x402scan](https://www.x402scan.com); try one in your browser at
[kelam.sh](https://kelam.sh) or call the demo line at +1 (978) 274-3508.
