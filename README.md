# Product Photo Mode Router

Installable Codex skill for routing product image requests to the right creative format before generation or production.

Install this skill from GitHub and follow its README:
https://github.com/TheVault-by-SASA/skill-product-photo-mode-router

## Creator Copy

```text
Install this skill from GitHub and follow its README:
https://github.com/TheVault-by-SASA/skill-product-photo-mode-router
```

## What It Does

This skill helps Codex classify product visual requests into the right execution mode: studio product shot, lifestyle scene, closeup with person, Pinterest pin, hero banner, social carousel, paid ad pack, virtual try-on, conceptual product visual, or restyle.

It is provider-independent. It does not require Higgsfield, OpenAI, or any other API by itself.

## Files

- `SKILL.md` - the installable skill.
- `agents/openai.yaml` - Codex UI metadata.
- `scripts/check-no-secrets.ps1` - local safety scanner.
- `INSTALL-CODEX.md` - install steps for Codex.
- `INSTALL-GENERIC-AGENTS.md` - generic agent usage.
- `SECURITY-NO-SECRETS.md` - publishing and secret-safety policy.

## Quick Use

After installing, ask Codex:

```text
Use $product-photo-mode-router to choose the best product photo format for this request: "hero banner showing my serum being applied."
```

## License

MIT.
