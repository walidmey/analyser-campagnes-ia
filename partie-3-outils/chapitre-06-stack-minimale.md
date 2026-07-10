# La stack minimale (accessible à tous)

{% hint style="info" %}
Tout ce dont vous avez besoin pour appliquer la méthode de ce guide : les interfaces natives de vos plateformes publicitaires, un tableur, et un LLM. Rien de plus.
{% endhint %}

## Ce que j'utilise vraiment (liste courte)

La plupart des guides sur l'IA marketing vous recommandent 8 outils dont 6 payants. Voici ce qui est réellement nécessaire pour commencer.

### Pour la collecte de données

**Les interfaces natives** — Google Ads, Meta Ads Manager, LinkedIn Campaign Manager. L'export CSV natif de ces plateformes suffit largement. Pas besoin de connecteur API ou d'agrégateur tiers pour commencer.

**Google Sheets ou Excel** — Pour la structuration rapide si vous gérez plusieurs sources. Pas de formule complexe requise : juste copier-coller les exports dans un seul document avec des onglets par plateforme.

{% hint style="success" %}
**Raccourci pratique :** Vous pouvez aussi coller directement les tableaux copiés depuis l'interface web (sans passer par CSV) dans Claude ou ChatGPT. La plupart des LLMs lisent correctement les tableaux HTML copiés depuis un navigateur.
{% endhint %}

### Pour l'analyse IA

**Claude** (claude.ai) ou **ChatGPT** (chat.openai.com) — Les deux fonctionnent avec les prompts de ce guide. J'utilise Claude pour les analyses longues (meilleure gestion du contexte étendu) et ChatGPT quand j'ai besoin de vitesse sur des sessions courtes.

**Version gratuite ou payante ?**
- Version gratuite : suffisante pour des analyses hebdomadaires avec des volumes modérés
- Version payante (Claude Pro ou ChatGPT Plus) : recommandée si vous gérez plusieurs comptes ou des exports volumineux (contexte étendu, pas de limites de messages)

### Pour la synthèse et le reporting

**Google Docs ou Notion** — Pour stocker les Notes de campagne (voir partie 2). Pas besoin d'un outil de reporting avancé si vous produisez la synthèse narrative avec l'IA.

---

## Ce que vous n'avez pas besoin d'acheter maintenant

- **Un connecteur de données** (Supermetrics, Funnel.io) : utile à partir de 5+ comptes ou si vous automatisez le processus. Pas pour démarrer.
- **Un dashboard BI** (Looker Studio, Power BI) : la synthèse narrative produite par l'IA est plus lisible qu'un dashboard pour la prise de décision hebdomadaire.
- **Un outil d'attribution multi-touch** : votre CPA plateforme suffit pour prendre des décisions hebdomadaires. L'attribution avancée est pour les comptes avec des volumes importants et plusieurs points de contact.

{% hint style="warning" %}
**Piège classique :** Passer 2 semaines à configurer un système de reporting automatisé avant d'avoir fait sa première analyse IA manuelle. La méthode d'abord. Les outils après, quand le processus est rodé.
{% endhint %}

---

## Quand upgrader sa stack

Vous avez besoin d'outils plus avancés quand :
- Vous gérez **5 comptes ou plus** (le copier-coller manuel devient une goulot d'étranglement)
- Vous avez des **budgets > 10k CHF/mois** (l'enjeu justifie l'investissement dans des outils)
- Vous avez besoin de **reportings clients automatisés** (fréquence hebdomadaire ou biweekly)
- Vous voulez **automatiser la détection d'anomalies** sans session manuelle

C'est pour ces cas que j'ai développé AdsLens.

---

**Chapitre suivant →** [AdsLens — aller plus loin](chapitre-07-adslens.md)
