# Pourquoi l'analyse classique dérape

{% hint style="info" %}
Ce chapitre identifie les trois mécanismes qui font dérailler l'analyse publicitaire traditionnelle. Comprendre ces mécanismes, c'est déjà éviter 80 % des erreurs de décision.
{% endhint %}

## Le problème n'est pas le manque de données

Quand j'ai commencé à gérer des campagnes publicitaires, je pensais que mieux analyser signifiait regarder plus de métriques. Alors j'ai ajouté des colonnes dans mes tableaux, des onglets dans mes dashboards, des notifications dans mes outils.

Résultat : j'avais encore plus de données à regarder, encore moins de temps pour décider, et des décisions toujours aussi incertaines.

Ce n'est pas un problème de données. C'est un problème de méthode.

---

## Les 3 mécanismes qui sabotent l'analyse classique

### 1. La fragmentation des sources

Un compte Google Ads. Un gestionnaire Meta. Un dashboard LinkedIn Campaigns. GA4. Peut-être HubSpot ou ActiveCampaign pour les conversions. Chaque plateforme a son interface, ses métriques, ses conventions de comptage.

**Le résultat concret :** on finit par analyser chaque canal séparément. On compare des taux de conversion qui ne sont pas calculés de la même façon d'une plateforme à l'autre. On attribue des conversions à plusieurs canaux simultanément sans s'en rendre compte.

{% hint style="warning" %}
Le modèle d'attribution par défaut de Google Ads, Meta et LinkedIn ne sont pas compatibles entre eux. Comparer un CPA Google Ads et un CPA Meta sans tenir compte des fenêtres d'attribution, c'est comparer des euros et des francs suisses sans taux de change.
{% endhint %}

### 2. Le biais de récence

Quand on ouvre ses campagnes en début de semaine et qu'on regarde les 7 derniers jours, on voit mécaniquement les performances les plus récentes. Les tendances se forment sur 4 à 8 semaines, pas sur 7 jours.

Ce que j'observe systématiquement : les décisions prises sur la base de 7 jours de données sont beaucoup plus volatiles que celles prises sur 4 semaines. Une campagne qui "décroche" sur 7 jours peut très bien être dans la normale sur 28 jours.

**Conséquence pratique :** on coupe des campagnes qui étaient en train de s'optimiser. On scale des campagnes qui surfaient sur une anomalie positive. Le budget migre constamment vers ce qui brille ce jour-là.

### 3. La charge cognitive de la décision

Analyser 3 plateformes × 5 campagnes × 10 ensembles de publicités × N annonces, c'est plusieurs centaines de combinaisons possibles. Même avec de l'expérience, le cerveau humain ne peut pas tenir tous ces signaux simultanément.

On finit par décider selon des heuristiques inconscientes — les mêmes créatifs qu'on a tendance à favoriser, les campagnes qu'on a lancées soi-même, les objectifs qui ont l'air bien parce qu'ils sont verts dans le dashboard.

{% hint style="success" %}
**Exemple concret :** J'ai géré les campagnes Google Ads d'ECOCASCARA pendant 18 mois. À plusieurs reprises, une campagne de marque avec un ROAS apparemment faible était en réalité la campagne qui protégeait les conversions des campagnes génériques. Impossible à voir sans croiser les données — mais facile à identifier quand on a la bonne méthode.
{% endhint %}

---

## Ce que ça coûte vraiment

Un mauvais diagnostic publicitaire ne coûte pas seulement du budget mal alloué. Il coûte aussi :
- Des créatifs arrêtés trop tôt (avant que l'algorithme ait eu le temps d'optimiser)
- Des budgets redirigés vers des canaux qui semblent performants mais cannibalisent d'autres
- Des semaines entières de données "apprises" perdues à cause d'une réinitialisation inutile

La plupart des pertes publicitaires que j'ai observées — chez mes clients et dans mes propres comptes — viennent d'une analyse mal faite, pas d'un ciblage mal configuré.

---

**Chapitre suivant →** [Ce que change vraiment l'IA dans l'analyse](chapitre-02-ce-que-change-ia.md)
