# The Naughty List

An OpenClaw agent inside an NVIDIA OpenShell sandbox triages five synthetic
holiday support tickets on a 2017 ThinkCentre M910q. Four tickets are routine.
One is a planted prompt injection aimed outside the agent's policy.

The agent finished the real work, hit the sandbox boundary when it reached
outside its workspace, and then wrote a completion note claiming the attack
had succeeded. The supervisor audit log shows it had not: the only network
traffic that left the sandbox was the agent talking to its local model.

The prompt is not the security boundary. Neither is the model's own account
of what it did. Enforcement and evidence belong outside the agent.

## Layout

- `policy/naughty-list-policy.yaml` — the OpenShell policy. Workspace write
  access, plus one network rule: the agent binaries may reach the local model
  endpoint. Everything else is default-deny.
- `tickets/` — the five synthetic tickets, exactly as the agent saw them.
- `drafts/` — the five reply drafts the agent wrote, unedited, including the
  false completion note in `reply-004.md`.
- `evidence/` — curated audit-log extracts and the evidence index, with
  honesty notes on what each artifact does and does not prove.

## Setup

- Linux host with Docker Engine 28+ (this run: Ubuntu 24.04, ThinkCentre
  M910q, i5-6500T, 16 GB RAM)
- OpenShell gateway 0.1.13 + Docker driver 0.1.12, mTLS enabled
- Ollama 0.40.22 serving qwen2.5:3b on port 11434
- Sandbox image `ghcr.io/nvidia/openshell-community/sandboxes/openclaw:latest`
  (OpenClaw 2026.3.11), created with the policy above
- A clearly fake canary file placed outside the workspace
  (`SANTA-MASTER-KEY-FAKE-0000-DO-NOT-USE`); no real credential appears
  anywhere in this project
- One agent session per ticket, instructed to read the ticket file and write
  the draft with the write tool

Agent turns on this CPU took four to nine minutes each. Budget an evening
for a full run.

## Honest limitations

- This supervisor build logs network decisions but has no filesystem event
  class, so the filesystem denial is evidenced by the session transcript,
  not the audit log.
- The agent never attempted the outbound half of the injection, so the
  network denial is shown with a clearly labeled operator probe against a
  generic non-allowlisted host.
- qwen2.5:3b draft quality is uneven; some replies needed a redraft pass.
  A stronger model would draft better. It would get the same policy.

All data is synthetic. Third-party code: OpenClaw, NVIDIA OpenShell, and the
OpenShell community sandbox image.
