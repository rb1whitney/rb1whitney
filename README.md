# Hi, I'm Richard

By day I lead platform engineering: Terraform, Kubernetes, Vault, and the teams that depend on them. By night I go down rabbit holes.

This page is the rabbit holes. I'm not an expert in most of what's here. I'm curious, and I'm learning. Most of it started as a question. I build something small to find out, break it, and write down what happened. Some of it turned into an article. Some of it is just code I wanted to exist.

## Questions I've been chasing

**Why not just double down on one coding harness?**
Because one vendor picks your models, and one model misses its own blind spots. I built three standalone plugins sharing one file-based board so Claude Code, Antigravity and pi can plan, argue with proof and review each other without me copying messages between terminals. Three copies of the same model just agreed on a nonexistent error in 58 seconds — it takes a different model, and a problem big enough to split.
[The story](https://medium.com/@rb1whitney/one-harness-is-the-easy-answer-its-also-wrong-af6cd0ed273e) · [claude-swarm-bridge](https://github.com/rb1whitney/claude-swarm-bridge) · [agy-swarm-bridge](https://github.com/rb1whitney/agy-swarm-bridge) · [pi-swarm-bridge](https://github.com/rb1whitney/pi-swarm-bridge)

**What part of the work can't you hand to an agent?**
The journey. Agents moved an app from my laptop to GKE in less than a day, and they can out-produce me on volume every time. The learning still came from proving it out, staying curious a little longer, and giving teams room to learn instead of competing with a machine at being a flood.
[The story](https://medium.com/@rb1whitney/you-can-hand-off-the-work-not-the-journey-2b3c040d8064)

**Do coding agents work better with a map of the code, or is search enough?**
I ran 115 small agent tests for $1.15. Search beat the first graph tool I tried. A single, narrower graph query then cost about a third as much as search, but its answers were a bit less accurate. Agents also trusted the graph and rarely checked it.
[The story](https://medium.com/@rb1whitney/semantic-code-graphs-work-thats-the-problem-d76d4552e6b9) · [What I found, and what not to claim](https://github.com/rb1whitney/ast-context-map/blob/main/research/graph-of-graphs/FINDINGS.md) · [ast-context-map](https://github.com/rb1whitney/ast-context-map)

**If it runs on my laptop, how far is it from the cloud?**
Further than the manifests suggest. The same app ran on k3s, GKE and EKS. Identity, quotas, cost and teardown didn't come along for free.
[The story](https://medium.com/@rb1whitney/your-laptop-cluster-isnt-the-cloud-0e86f0030443) · [managed-cloud-infra](https://github.com/rb1whitney/managed-cloud-infra)

**Can I define an agent once and use it in every tool?**
Mostly. The file formats were the easy part. Each tool's defaults were the hard part.
[The story](https://medium.com/@rb1whitney/taming-multi-agent-workflows-7eec951375cf) · [agentic-project-factory](https://github.com/rb1whitney/agentic-project-factory)

**What if secrets were declared like everything else?**
I've been poking at this one since a [shell script version](https://github.com/rb1whitney/vault_controller_example) in 2020.
[The story](https://medium.com/@rb1whitney/your-terraform-ports-your-secrets-dont-2cff14cf4886) · [vault_controller](https://github.com/rb1whitney/vault_controller)

**Can a math solver tell me if my cloud networks will collide?**
No article, just a rabbit hole into Z3, AWS and GCP.
[nit-fabric](https://github.com/rb1whitney/nit-fabric)

## Still wondering

- Can a shared agent board reach past one machine without turning into a heavy control plane?
- How do you get an agent to doubt an answer that looks right?
- How much platform is too much for the team that has to use it?

If you've worked on any of these, or think I got something wrong, open an issue. I'd like to hear it.

## All of it in one place

| Question | Code | Writing |
| --- | --- | --- |
| One coding harness or a team? | [claude-swarm-bridge](https://github.com/rb1whitney/claude-swarm-bridge), [agy-swarm-bridge](https://github.com/rb1whitney/agy-swarm-bridge), [pi-swarm-bridge](https://github.com/rb1whitney/pi-swarm-bridge) | [One Harness Is the Easy Answer. It's Also Wrong.](https://medium.com/@rb1whitney/one-harness-is-the-easy-answer-its-also-wrong-af6cd0ed273e) |
| What can't you hand off to an agent? | — | [You Can Hand Off the Work. Not the Journey.](https://medium.com/@rb1whitney/you-can-hand-off-the-work-not-the-journey-2b3c040d8064) |
| Map or search for coding agents? | [ast-context-map](https://github.com/rb1whitney/ast-context-map) | [Stop Dumping Raw Code into LLMs](https://medium.com/@rb1whitney/stop-dumping-raw-code-into-llms-why-semantic-graphs-lead-to-scalable-ai-agents-707c9c3220b0), then [Semantic Code Graphs Work. That's the Problem.](https://medium.com/@rb1whitney/semantic-code-graphs-work-thats-the-problem-d76d4552e6b9) |
| How far is my laptop from the cloud? | [managed-cloud-infra](https://github.com/rb1whitney/managed-cloud-infra) | [Your Laptop Cluster Isn't the Cloud](https://medium.com/@rb1whitney/your-laptop-cluster-isnt-the-cloud-0e86f0030443) |
| One agent, every tool? | [agentic-project-factory](https://github.com/rb1whitney/agentic-project-factory) | [Taming Multi-Agent Workflows](https://medium.com/@rb1whitney/taming-multi-agent-workflows-7eec951375cf) |
| Can secrets be declared too? | [vault_controller](https://github.com/rb1whitney/vault_controller) | [Your Terraform Ports. Your Secrets Don't.](https://medium.com/@rb1whitney/your-terraform-ports-your-secrets-dont-2cff14cf4886) |
| Who should own what on a platform? | [cloud-boot-app](https://github.com/rb1whitney/cloud-boot-app) | [One Platform Failed Our App Teams. The Other Failed Us.](https://medium.com/@rb1whitney/one-platform-failed-our-app-teams-the-other-failed-us-97cfcbd92f0b) |
| Will my cloud networks collide? | [nit-fabric](https://github.com/rb1whitney/nit-fabric) | Not yet |

## Elsewhere

[Writing on Medium](https://medium.com/@rb1whitney) · [LinkedIn](https://www.linkedin.com/in/richard-whitney-0393b11a/) · [Vault is for everyone](https://youtu.be/K2HrZUC8UTY) (talk)
