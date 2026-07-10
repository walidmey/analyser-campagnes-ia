# Temps 1 — Collecter et structurer (10 min)

{% hint style="info" %}
L'objectif de ce premier temps : avoir toutes vos données dans un format unique, comparable, prêt à être analysé par l'IA. Si vous bâclez cette étape, l'analyse sera faussée dès le départ.
{% endhint %}

## Quelles données exporter

Je travaille systématiquement avec une fenêtre de **28 jours glissants** — jamais 7 jours. Pourquoi ? Parce que 7 jours sont trop sensibles aux fluctuations court-terme et aux biais de jour de semaine (le lundi n'est pas le samedi).

**Pour chaque plateforme, j'exporte :**

{% tabs %}
{% tab title="Google Ads" %}
**Rapport à exporter :** Campagnes → Colonnes personnalisées

Colonnes à inclure :
- Campagne / Groupe d'annonces
- Impressions / Clics / CTR
- Coût / CPC moyen
- Conversions / Taux de conversion / CPA
- Valeur de conversion / ROAS (si e-commerce)

Format : CSV, période 28 jours, comparaison avec les 28 jours précédents.
{% endtab %}
{% tab title="Meta Ads" %}
**Rapport à exporter :** Ads Manager → Colonnes personnalisées

Colonnes à inclure :
- Ensemble de publicités / Annonce
- Portée / Impressions / CPM
- Clics / CPC / CTR
- Résultats (conversions configurées) / Coût par résultat
- Fréquence (important pour détecter la saturation d'audience)

Format : CSV, période 28 jours.

⚠️ Attention : "Résultats" Meta peut inclure différents types d'événements. Vérifier que vous exportez le bon objectif de conversion.
{% endtab %}
{% tab title="LinkedIn Ads" %}
**Rapport à exporter :** Campaign Manager → Performance

Colonnes à inclure :
- Campagne / Ciblage
- Impressions / Clics / CTR
- Dépenses / CPC / CPL
- Leads générés / Taux de conversion

Format : CSV ou copie manuelle si export limité.
{% endtab %}
{% endtabs %}

---

## La structure unifiée

Une fois les exports en main, je crée un document de contexte structuré. Ce n'est pas forcément un tableau Excel — c'est souvent un simple texte structuré que je colle directement dans Claude ou ChatGPT.

**Format que j'utilise :**

```
=== GOOGLE ADS — 28 derniers jours ===
[Données exportées ou copiées ici]

=== META ADS — 28 derniers jours ===
[Données exportées ou copiées ici]

=== LINKEDIN ADS — 28 derniers jours (si actif) ===
[Données exportées ou copiées ici]

=== CONTEXTE ===
Budget total mensuel : X CHF/EUR
Objectifs : [conversions site / leads / ventes e-commerce]
CPA cible : X CHF/EUR
ROAS minimum : X (si e-commerce)
Particularités de la période : [saisonnalité, événements, promotions en cours]
```

{% hint style="success" %}
**Astuce pratique :** Pour les tableaux CSV volumineux, je copie uniquement les 20-30 lignes les plus significatives (les campagnes actives avec dépenses > 0) et j'ignore les lignes à zéro. L'IA n'a pas besoin de voir toutes les lignes — elle a besoin des données pertinentes.
{% endhint %}

---

## Ce que j'inclus systématiquement dans le contexte

Le contexte est aussi important que les données elles-mêmes. L'IA ne peut pas évaluer si un CPA de 45 CHF est bon ou mauvais sans savoir votre marge produit. Elle ne peut pas détecter une anomalie de saisonnalité sans savoir que vous êtes dans le B2B et que les vacances scolaires font chuter vos conversions.

**Le contexte minimal :**
- Secteur d'activité et type de conversion (lead, achat, inscription)
- CPA cible et/ou ROAS minimum acceptable
- Budget total de la période
- Toute particularité de la période (promo, lancement, saisonnalité connue)

---

**Chapitre suivant →** [Temps 2 — L'analyse IA](chapitre-04-analyse-ia.md)
