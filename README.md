# Skill Rose — 0.1.97

Skill pour écrire, corriger et faire tourner des programmes dans le langage
**Rose 0.1.97** (français, arithmétique exacte, calcul formel multi-variables,
JIT/AOT/WASM, Android, extension VS Code).

## Contenu

```
rose-dev/
  SKILL.md              le skill principal (règles, pièges, architecture,
                        état 0.1.97, self-host partiel, pas de HIR/MIR)
  references/
    syntaxe.md          toute la syntaxe Rose, y compris >>~ et >>~*
    cli.md              la ligne de commande : run / latex / comp / orc /
                        link / info / console, REPL, AOT, installation
  tour.rose             exemple vivant de toute la syntaxe
```

## Installation

Pour **opencode** : dépose `rose-dev/` dans `.opencode/skills/`.

Pour tout autre agent qui lit des skills au format Markdown : `SKILL.md`
porte le frontmatter `name` / `description` attendu.

## Téléchargement

- ZIP : <https://github.com/Stef302/Rose-skill/raw/main/rose-skill.zip>
- Miroir sur le site Rose : <https://stef302.github.io/Rose/telechargements/rose-skill.zip>

Vérifier l'empreinte avec `sha256sum rose-skill.zip` ; elle est publiée dans
`docs/telechargements/SHA256SUMS` du dépôt `Stef302/Rose`.

## Vérifier que ça marche

```bash
cd rose && ./rose exemples/tour.rose
```

Le programme doit afficher les formules LaTeX et les résultats attendus.
