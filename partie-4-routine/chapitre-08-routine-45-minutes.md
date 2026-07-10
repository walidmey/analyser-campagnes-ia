# La routine hebdo 45 minutes

{% hint style="info" %}
Cette routine fonctionne parce qu'elle est fixe. Même heure, même jour, même processus. La régularité est le seul vrai levier de qualité dans l'analyse publicitaire.
{% endhint %}

## Quand faire l'analyse

**Lundi matin, entre 8h et 10h.** Avant de regarder vos messages, avant de prendre des décisions sur autre chose.

Pourquoi le lundi ? Parce que les données du week-end sont disponibles, et parce que c'est le bon moment pour décider des ajustements de la semaine qui commence. Les décisions lundi matin ont 5 jours d'effet avant le prochain point. Les décisions vendredi ont 3 jours (souvent les moins représentatifs du cycle publicitaire).

Pourquoi pas le vendredi ? Parce que les performances du vendredi et du week-end sont atypiques sur la plupart des secteurs B2B. Et parce que modifier des campagnes avant le week-end avec des données partielles est risqué.

{% hint style="warning" %}
Si votre secteur est B2C ou e-commerce, la saisonnalité week-end peut être différente. Adaptez le jour de l'analyse à votre cycle de performance réel — mais restez fixe sur un créneau.
{% endhint %}

---

## Le déroulement minute par minute

{% stepper %}
{% step %}
### 0-10 min — Export et structuration des données

- Ouvrir Google Ads → exporter le rapport 28 jours
- Ouvrir Meta Ads Manager → exporter le rapport 28 jours
- Ouvrir LinkedIn Campaign Manager (si actif) → exporter le rapport 28 jours
- Coller les données dans votre document de contexte structuré (voir Partie 2)
- Ajouter le contexte : budget, objectifs, particularités de la période

**Objectif :** Avoir un seul document prêt à coller dans votre LLM.
{% endstep %}
{% step %}
### 10-30 min — Session d'analyse IA

- Ouvrir Claude ou ChatGPT dans une nouvelle session (nouvelle session = pas de confusion avec des analyses précédentes)
- Lancer les 4 prompts en séquence (Partie 2, Chapitre 4)
- Lire chaque réponse avant de lancer le suivant
- Annoter mentalement ce qui vous surprend ou ce que vous voulez vérifier

**Objectif :** Avoir la liste d'actions priorisées + la synthèse narrative.
{% endstep %}
{% step %}
### 30-40 min — Validation et vérification

- Pour chaque action recommandée, ouvrir la campagne concernée et vérifier manuellement
- Confirmer que la recommandation s'appuie sur des données suffisantes (pas une anomalie d'une seule journée)
- Écarter les recommandations que votre connaissance du compte invalide

**Objectif :** Filtrer les faux positifs avant d'agir.
{% endstep %}
{% step %}
### 40-45 min — Rédaction de la Note de campagne

- Copier le template de Note de campagne (Partie 2, Chapitre 5)
- Remplir les actions validées + la synthèse narrative produite par l'IA
- Sauvegarder dans votre dossier de suivi (Google Docs, Notion, peu importe)

**Objectif :** Un document qui trace les décisions prises et les décisions futures.
{% endstep %}
{% endstepper %}

---

## Ce que je fais en dehors de la session hebdomadaire

La session hebdomadaire couvre 80 % du travail d'analyse. Mais il y a des signaux qui nécessitent une attention intermédiaire.

**Alertes natives que j'active :**
- Google Ads : alerte si le budget quotidien est dépassé de 20 %
- Meta Ads : alerte si le CPA dépasse 2× le CPA cible
- Ces alertes sont simples à configurer et évitent les mauvaises surprises entre deux sessions

**Quand est-ce que je casse la routine ?**
- Si une alerte native se déclenche → session d'analyse express (15 min, juste les données concernées)
- Si un test publicitaire majeur est en cours → un point supplémentaire à mi-semaine (30 min)

{% hint style="success" %}
**Règle que je m'impose :** si je dois regarder mes campagnes plus de 2 fois par semaine en dehors des alertes automatiques, c'est que quelque chose ne va pas dans ma configuration ou mon ciblage. Les bonnes campagnes n'ont pas besoin d'attention quotidienne.
{% endhint %}

---

## La première fois

La première session d'analyse IA prend toujours plus longtemps — 90 minutes au lieu de 45. C'est normal. Vous calibrez votre format de données, vous testez les prompts, vous apprenez à lire les réponses de l'IA.

À partir de la deuxième session, si vous réutilisez le même format de contexte et les mêmes prompts, vous descendez à 60 minutes. À partir de la troisième, vous êtes à 45.

---

**Chapitre suivant →** [Les 5 pièges à éviter](chapitre-09-pieges.md)
