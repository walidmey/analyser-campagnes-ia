# Temps 2 — L'analyse IA (20 min)

{% hint style="info" %}
C'est l'étape centrale. J'utilise Claude (ou ChatGPT selon la tâche) pour détecter des patterns, générer des hypothèses et identifier ce que je n'aurais pas cherché moi-même. La session dure 20 minutes et se fait en 4 prompts.
{% endhint %}

## Pourquoi 4 prompts plutôt qu'un seul

Il m'a fallu du temps pour comprendre ça : un seul prompt "analyse mes campagnes et dis-moi ce qui ne va pas" produit une analyse superficielle. L'IA balaye, donne quelques observations générales, et s'arrête là.

La vraie valeur vient des prompts en séquence, où chaque réponse enrichit le contexte pour le suivant. Voici ma séquence complète.

---

## Les 4 prompts de ma session d'analyse

{% stepper %}
{% step %}
### Prompt 1 — Structuration et vue d'ensemble

**Objectif :** Faire lire les données à l'IA et obtenir une vue d'ensemble objective.

```
Tu es un analyste publicitaire senior. 
Voici les données de performance de mes campagnes sur les 28 derniers jours (comparées aux 28 jours précédents) :

[COLLER LES DONNÉES STRUCTURÉES]

Ta mission :
1. Confirme que tu as bien compris la structure des données (quelles plateformes, quels indicateurs).
2. Donne-moi les 5 observations les plus importantes — sans recommandations pour l'instant, juste ce que tu vois.
3. Identifie les 3 métriques qui ont le plus varié (positivement ou négativement) par rapport à la période précédente.
```

**Ce que j'attends :** Une lecture factuelle des données, pas des recommandations prématurées.
{% endstep %}
{% step %}
### Prompt 2 — Détection d'anomalies

**Objectif :** Aller au-delà de ce que je cherche consciemment.

```
En te basant sur les données que je t'ai fournies et tes 5 observations :

Identifie les 3 anomalies les plus significatives. 
Une anomalie peut être :
- Une métrique qui sort de sa tendance normale
- Un écart inexpliqué entre deux campagnes similaires
- Un signal faible qui mérite attention mais ne serait pas visible au premier coup d'œil

Pour chaque anomalie : décris ce que tu vois + propose une hypothèse d'explication.
```

**Ce que j'attends :** Des patterns que je n'aurais pas cherché moi-même. L'IA scanne sans biais de sélection.
{% endstep %}
{% step %}
### Prompt 3 — Diagnostic par canal

**Objectif :** Évaluer la performance relative de chaque canal avec une grille standard.

```
Pour chaque canal (Google Ads / Meta Ads / LinkedIn Ads, selon les données disponibles), 
évalue la performance avec 4 critères : SCALE / OPTIMIZE / MONITOR / PAUSE

- SCALE : performances au-dessus des objectifs, potentiel non exploité → augmenter le budget
- OPTIMIZE : performances correctes mais améliorables → ajuster sans risque
- MONITOR : signal d'alerte, surveiller de près sur 7 jours avant de décider
- PAUSE : sous-performance confirmée → arrêter ou couper

Justifie chaque score en 1-2 phrases basées sur les données.
```

{% hint style="success" %}
**Exemple de résultat :** "Google Ads — Search [OPTIMIZE] : CPA à 38 CHF vs cible 40 CHF, CTR stable, mais les 3 dernières semaines montrent une légère hausse du CPC (+12%). Ajuster les enchères max sur les groupes à forte dépense avant que la marge se resserre."
{% endhint %}
{% endstep %}
{% step %}
### Prompt 4 — Synthèse et priorisation

**Objectif :** Obtenir une liste d'actions concrètes, classées par priorité.

```
Sur la base de l'analyse précédente, donne-moi :

1. Les 3 actions à faire CETTE SEMAINE (impact immédiat sur le budget ou la performance)
2. Les 2 tests à lancer D'ICI 2 SEMAINES (pour améliorer les résultats sur la durée)
3. Un résumé narratif de 5-6 phrases expliquant l'état global du compte — comme si tu devais l'expliquer à quelqu'un qui ne gère pas les campagnes.

Le résumé doit être en français, ton professionnel mais accessible.
```

**Ce que j'attends :** Une liste directement actionnable et un texte que je peux réutiliser dans un rapport.
{% endstep %}
{% endstepper %}

---

## Comment je valide les recommandations

Les recommandations de l'IA sont des hypothèses, pas des vérités. Avant d'agir, je passe chaque recommandation par un filtre simple :

- **Est-ce que ça colle avec ce que je sais du compte ?** (saisonnalité, historique, audience)
- **Est-ce que la donnée qui justifie cette recommandation est fiable ?** (sample size suffisante, pas une anomalie isolée)
- **Est-ce que je serais à l'aise pour expliquer cette décision à mon client ?**

Si la réponse à ces trois questions est oui → j'agis. Sinon → je creuse.

{% hint style="warning" %}
Je n'implémente jamais une recommandation de l'IA sans avoir regardé manuellement la campagne concernée. L'IA détecte, vous décidez.
{% endhint %}

---

**Chapitre suivant →** [Temps 3 — La décision](chapitre-05-decision.md)
