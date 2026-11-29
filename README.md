# Dominik Bullo

Tech Lead, Architecture & Platforms  
Stockholm, Sweden · [bullo.se](https://bullo.se) · [LinkedIn](https://linkedin.com/in/bullodominik)

---

### Machine Setup

Declarative configuration for all my machines. One command to reproduce the full environment — packages, dotfiles, secrets, and system settings on any host.

```bash
nix run .#build-switch
```

**[dominikbullo/ai-setup](https://github.com/dominikbullo/ai-setup)** — Agents and skills for engineering used daily. Includes energy domain-specific knowledge. 

```bash
# Agents
git clone https://github.com/dominikbullo/ai-setup ~/ai-setup && ~/ai-setup/scripts/link-agents.sh

# Skills
npx skills@latest add dominikbullo/ai-setup --global --all
```
