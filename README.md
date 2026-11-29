# Dominik Bullo

Tech Lead, Architecture & Platforms  
Stockholm, Sweden · [bullo.se](https://bullo.se) · [LinkedIn](https://linkedin.com/in/bullodominik)

---

### Now

- Real-time control of batteries, wind and hydro for the Nordic grid.
- Fleet of coding agents that ships PRs across my repos, with [a contribution upstream](https://github.com/kunchenguid/firstmate/pull/8600) to firstmate.
- Homelab on Talos Kubernetes, all GitOps.

### Machine Setup

Declarative configuration for all my machines. One command to reproduce the full environment: packages, dotfiles, secrets and system settings on any host.

```bash
nix run .#build-switch
```

**[dominikbullo/ai-setup](https://github.com/dominikbullo/ai-setup):** Agents and skills for engineering used daily. Includes energy domain-specific knowledge.

```bash
# Agents
git clone https://github.com/dominikbullo/ai-setup ~/ai-setup && ~/ai-setup/scripts/link-agents.sh

# Skills
npx skills@latest add dominikbullo/ai-setup --global --all
```

### Writing

[Zombie Thread: Redesigning a BESS Controller for FCR](https://bullo.se/blog/bess-controller-rewrite)
