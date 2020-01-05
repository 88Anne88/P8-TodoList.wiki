# Comparatif de notre application avec un site concurrent

### Analyse du site [todolistme.net](http://todolistme.net)

### Outils d’audit utilisé : 
* Dev Tool / Lighthouse (Chrome)
* Simulation Device= Mobile (Nexus5X)
* Throttling=Simulated slow 4G/4x CPU slowdown

Le résultat de l'audit est divisé en quatre catégories :
* Performance,Accessibilité,Bonnes Pratiques,SEO.
![recap performances site concurrent](https://zupimages.net/up/20/01/kuct.png)
## Performance
Le site todolistme.net obtient un score de **61%** avec un Speed Index de **4,2**s.
![resultat performance](https://zupimages.net/up/20/01/0i2t.png)
Performance breakdown

La page utilise le plus de temps sur du « scripting ».(parse/compile)
Dont 46 % a évaluer du script ; notamment d’API tierce (ex googlesyndication, facebook)
![performance breakdown](https://zupimages.net/up/20/01/oafp.png)

Des api tierces ralentissent le chargement de la page et des requêtes à des apis tierces ne sont pas priorisées.(twitter,amazon,googlesyndication etc)

D’après l’analyse du « coverage » des ressources sont inutilisées et ralentissent le rendering notamment Jquery(76,2 % de bytes inutilisés)

![api tierces](https://zupimages.net/up/20/01/i5zh.png)
![details ralentissements](https://zupimages.net/up/20/01/8ea7.png)

### Analyse des requêtes avec [webpagetest.org](http://webpagetest.org):
![mapping request](https://zupimages.net/up/20/01/cjm2.png)

L'accessibilité est mauvaise, les contrastes de couleurs ne sont pas assez prononcés.
![image accessiblity](https://zupimages.net/up/20/01/6lhx.png)

Les bonnes pratiques sont moyennes
![resultat bonnes pratiques](https://zupimages.net/up/20/01/e94e.png)

# Comparatif de performance de notre application avant/après optimisation
![resultats todoApp avant optimisations](https://zupimages.net/up/20/01/lwkk.png) ![resultats notre todoApp après optimisations](https://zupimages.net/up/20/01/nexg.png)
![details performance apres optimisation](https://zupimages.net/up/20/01/8sbe.png)

![breakdown avant](https://zupimages.net/up/20/01/31ts.png)
![breakdown apres](https://zupimages.net/up/20/01/pzj9.png)

# Recap des points d'optimisations apportés et préconisés
* **Optimiser et retirer le code inutile** : suppression de l’appel au fichier base.css et base.js qui étaient inutiles et appellaient un fichier learn.json inexistant provoquant une erreure et ralentissant le chargement de la page.
* Utilisation d'**un ratio de contraste** de couleur plus élevé sur les paragraphes afin d’améliorer l’accessibilité.
* Ajout d'un **label** à l’input de classe new-todo pour faciliter la navigation des technologies d’assistance à la lecture de contenu.
* Ajout d'une balise **meta description** dans le fichier index.html et  **meta name'viewport'** pour rendre le code **mobile friendly** et permettre un meilleur référencement par les moteurs de recherche.
* Préconisation d'utiliser le protocole **HTTP2** en production pour accélérer la connexion et **https** pour la sécurité.
* Minifier le code (css,javascript,html)
