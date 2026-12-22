# Hi, I'm Richard

By day I lead platform engineering: Terraform, Kubernetes, Vault, and the teams that depend on them. By night I go down rabbit holes.

This page is the rabbit holes. I'm not an expert in most of what's here. I'm curious, and I'm learning. Most of it started as a question. I build something small to find out, break it, and write down what happened. Some of it turned into an article. Some of it is just code I wanted to exist.

## Questions I've been chasing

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

- Do three coding agents beat one good one, or do they just agree with each other?
- How do you get an agent to doubt an answer that looks right?
- How much platform is too much for the team that has to use it?

If you've worked on any of these, or think I got something wrong, open an issue. I'd like to hear it.

## All of it in one place

| Question | Code | Writing |
| --- | --- | --- |
| Map or search for coding agents? | [ast-context-map](https://github.com/rb1whitney/ast-context-map) | [Stop Dumping Raw Code into LLMs](https://medium.com/@rb1whitney/stop-dumping-raw-code-into-llms-why-semantic-graphs-lead-to-scalable-ai-agents-707c9c3220b0), then [Semantic Code Graphs Work. That's the Problem.](https://medium.com/@rb1whitney/semantic-code-graphs-work-thats-the-problem-d76d4552e6b9) |
| How far is my laptop from the cloud? | [managed-cloud-infra](https://github.com/rb1whitney/managed-cloud-infra) | [Your Laptop Cluster Isn't the Cloud](https://medium.com/@rb1whitney/your-laptop-cluster-isnt-the-cloud-0e86f0030443) |
| One agent, every tool? | [agentic-project-factory](https://github.com/rb1whitney/agentic-project-factory) | [Taming Multi-Agent Workflows](https://medium.com/@rb1whitney/taming-multi-agent-workflows-7eec951375cf) |
| Can secrets be declared too? | [vault_controller](https://github.com/rb1whitney/vault_controller) | [Your Terraform Ports. Your Secrets Don't.](https://medium.com/@rb1whitney/your-terraform-ports-your-secrets-dont-2cff14cf4886) |
| Who should own what on a platform? | [cloud-boot-app](https://github.com/rb1whitney/cloud-boot-app) | [One Platform Failed Our App Teams. The Other Failed Us.](https://medium.com/@rb1whitney/one-platform-failed-our-app-teams-the-other-failed-us-97cfcbd92f0b) |
| Will my cloud networks collide? | [nit-fabric](https://github.com/rb1whitney/nit-fabric) | Not yet |

## Elsewhere

[Writing on Medium](https://medium.com/@rb1whitney) · [LinkedIn](https://www.linkedin.com/in/richard-whitney-0393b11a/) · [Vault is for everyone](https://youtu.be/K2HrZUC8UTY) (talk)
