# Les 5 pièges à éviter

{% hint style="info" %}
Ces pièges ne viennent pas de la théorie. Ils viennent de 10 ans de gestion de campagnes et de ce que j'ai observé en accompagnant des dizaines de PME via Automia. Chacun peut saboteur une bonne méthode.
{% endhint %}

## Piège 1 — Donner à l'IA les mauvaises données

C'est le piège fondamental. Si vous entrez des données mal structurées, incomplètes ou sur une mauvaise fenêtre temporelle, l'IA produit une analyse erronée avec une confiance apparente.

**Symptômes :** L'IA fait des recommandations qui ne collent pas avec ce que vous savez du compte. Elle confond des métriques entre plateformes. Elle identifie des "anomalies" qui n'en sont pas.

**Solution :** Relire votre document de contexte avant de lancer la session. Vérifier que les données couvrent bien 28 jours, que les colonnes sont cohérentes entre plateformes, et que le contexte (budget, objectifs, CPA cible) est complet.

{% hint style="danger" %}
L'IA ne sait pas quand vous lui donnez de mauvaises données. Elle analyse ce qu'elle reçoit et produit une réponse structurée quelle que soit la qualité de l'input. Le garbage in, garbage out s'applique ici avec une précision déconcertante.
{% endhint %}

---

## Piège 2 — Agir sur un seul prompt

La tentation est grande de coller ses données, de lancer un seul prompt "analyse mes campagnes", de lire la réponse et d'agir immédiatement. C'est la méthode qui génère le plus de faux positifs.

Un seul prompt donne une analyse de surface. La profondeur vient de la séquence : vue d'ensemble → anomalies → diagnostic par canal → priorisation. Chaque étape enrichit le contexte de la suivante.

**Solution :** Respecter les 4 prompts décrits au Chapitre 4. Ne pas en sauter. La durée totale est 20 minutes — pas 5.

---

## Piège 3 — Confondre corrélation et causalité

L'IA est excellente pour détecter des corrélations dans les données. Elle est mauvaise pour distinguer une corrélation significative d'une coïncidence.

**Exemple réel :** Une campagne Google Search affiche une baisse de CTR de 15 % sur 28 jours. L'IA suggère de revoir les annonces. Mais la vraie cause est une augmentation des enchères de vos concurrents sur ces mots-clés — ce qui a fait baisser votre position moyenne. Changer les annonces n'aurait rien changé.

**Solution :** Toujours demander à l'IA de proposer **plusieurs hypothèses** d'explication (au moins 2-3) plutôt qu'une seule. Vous choisissez ensuite l'hypothèse qui colle le mieux avec votre connaissance du compte.

{% hint style="warning" %}
L'IA a tendance à proposer l'hypothèse la plus plausible statistiquement. Mais les campagnes publicitaires vivent dans des marchés concurrentiels — la cause est souvent externe (concurrents, saisonnalité, événements sectoriels) et non interne (vos propres paramètres).
{% endhint %}

---

## Piège 4 — Ignorer la Note de campagne

Après une bonne session d'analyse, tout semble clair. Les décisions sont évidentes. Vous agissez, et deux semaines plus tard, vous ne vous souvenez plus pourquoi vous avez arrêté cette campagne.

Sans trace écrite, vous perdez :
- La capacité de mesurer si vos décisions ont eu l'effet attendu
- La possibilité d'expliquer vos choix à un client ou un manager
- La mémoire de compte qui évite de répéter les mêmes erreurs

**Solution :** La Note de campagne prend 5 minutes à remplir. Elle est non-négociable si vous gérez des comptes pour des tiers.

---

## Piège 5 — Sur-analyser les petits comptes

Ce piège est fréquent chez les personnes qui découvrent la méthode et qui l'appliquent à des comptes avec des budgets de 500 CHF/mois.

Avec un petit budget, les données sont insuffisantes pour des conclusions statistiquement fiables. L'IA détectera des "anomalies" qui ne sont en réalité que du bruit. Vous agirez sur des signaux qui n'en sont pas.

**Seuil indicatif pour une analyse fiable :** au moins 50 clics par campagne sur la période, et un minimum de 10 conversions (ou événements de valeur équivalente) sur 28 jours.

En dessous de ces volumes, l'analyse hebdomadaire détaillée est moins utile qu'une révision mensuelle.

{% hint style="success" %}
**Bonne nouvelle :** si vous gérez des comptes en dessous de ces seuils, la méthode reste utile pour la structuration des données et le scoring des canaux — mais avec une fréquence mensuelle plutôt qu'hebdomadaire.
{% endhint %}

---

## Pour conclure

Analyser des campagnes publicitaires avec l'IA, c'est d'abord une discipline. Les outils changent, les plateformes évoluent, les algorithmes se mettent à jour — la méthode, elle, reste stable.

Collecter des données propres. Analyser en séquence. Décider avec jugement. Documenter.

Ces quatre étapes sont applicables aujourd'hui, avec Claude gratuit et les exports natifs de vos plateformes. Elles seront toujours applicables dans 3 ans, même si les interfaces ont changé.

**Commencez ce lundi matin.**

---

> 💬 Vous avez une question sur cette méthode ? Tapez **ANALYSE** en commentaire sous le post LinkedIn associé, et partagez votre retour — j'y réponds personnellement.

> 🔗 [Walid Meystre](https://linkedin.com/in/walid-meystre) — Fondateur [Automia](https://automia.ch) — Créateur [AdsLens](https://adslens.app)
