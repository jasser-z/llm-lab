# Calcul Jasser et l’assistant de Polytechnique Sousse

**Jasser Zormati · 5DS · AWS Academy · us-east-1**

La version finale est **calcul-jasser:v2**. J’ai choisi la voie A pour entraîner un tuteur qui donne le carré ou le cube d’un entier de 11 à 30 et détaille le calcul. La version v1 permet de revenir à l’assistant de l’école.

[Infrastructure](#infrastructure) · [Mesures](#mesures) · [Registre S3](#registre-s3) · [Déploiements](#déploiements) · [Interface](#interface) · [Synthèse](#synthèse) · [Bonus A](#bonus-a) · [Bonus B](#bonus-b)

## Infrastructure

### 1. Nouveau départ

L’ancien dépôt a été renommé [llm-lab-ancien](https://github.com/jasser-z/llm-lab-ancien). Cette évaluation commence avec la [copie neuve du modèle du cours](https://github.com/jasser-z/llm-lab/commit/d65b3ce). L’ancienne pile, le dépôt ECR et le registre S3 ont été supprimés. Voici le contrôle effectué avec le SDK AWS avant la nouvelle création. Le numéro de compte est remplacé par COMPTE dans les extraits de commandes. Les sorties originales du notebook et les captures du pipeline montrent le nom réel du registre.

```text
us-east-1
Compte AWS : COMPTE
CloudFormation : Stack with id llm-lab does not exist
ECR : []
```

### 2. CloudFormation

Sorties de la pile à la création. L’adresse DNS est temporaire.

```text
{
  "InstanceId": "i-0f467412a7b70aa0c",
  "Url": "http://ec2-3-91-150-216.compute-1.amazonaws.com"
}
```

![Première réponse avec llama3.2:3b sur la nouvelle instance](rendu/pile.png)

### 3. Pipeline et retour arrière

Le modèle du cours contenait déjà le workflow. Son premier lancement automatique a rencontré un conflit avec la création du conteneur Ollama au démarrage de l’instance. [Nouvelle exécution après installation · d65b3ce](https://github.com/jasser-z/llm-lab/actions/runs/51991242141/attempts/2). Le pipeline du cours a permis de vérifier les cas suivants.

| Opération | Résultat vérifié |
| --- | --- |
| [Activation · 5f2b793](https://github.com/jasser-z/llm-lab/actions/runs/51992588277/attempts/1) | Image publiée dans ECR et version confirmée par l’API |
| [Ajout du prénom · 8000056](https://github.com/jasser-z/llm-lab/actions/runs/51992688501/attempts/1) | Nouvelle version en service |
| [Limite portée à 400 000 caractères · 4a6fe09](https://github.com/jasser-z/llm-lab/actions/runs/51992776501/attempts/1) | Échec de test_message_trop_long, déploiement ignoré, version précédente conservée |
| [Rétablissement de 4 000 · 71e44b5](https://github.com/jasser-z/llm-lab/actions/runs/51992835685/attempts/1) | Tests et déploiement validés |
| [Retour à la première version activée · 5f2b793](https://github.com/jasser-z/llm-lab/actions/runs/51992588277/attempts/2) | Version 5f2b793 |
| [Retour à la version corrigée · 71e44b5](https://github.com/jasser-z/llm-lab/actions/runs/51992835685/attempts/2) | Version 71e44b5 |

![Historique des workflows pendant le test de blocage](rendu/actions.png)

```text
E       AssertionError: assert 200 == 422
tests/test_api.py:59: AssertionError
FAILED tests/test_api.py::test_message_trop_long - AssertionError: assert 200 == 422
##[error]Process completed with exit code 1.
```

## Mesures

### 4. Modèle affiné de l’école

La même question sur l’adresse a été posée dans deux conversations neuves. Les captures utilisent les réponses de l’API sur EC2 via Systems Manager pour éviter de transmettre le code d’accès sur HTTP.

![Avant le changement de modèle](rendu/adresse-base.png)
![Après installation du modèle EPS](rendu/adresse.png)

```text
llama3.2:3b                  rappel moyen  41.8 % · réponses à plus de 80 % : 0/5 · 2.1 tokens/s · 187 s
eps-assistant                rappel moyen 100.0 % · réponses à plus de 80 % : 5/5 · 2.4 tokens/s · 83 s
```

Le test sur l’internat illustre une limite. Le modèle affirme qu’un foyer est proposé, mais il ne dispose pas d’une information fiable pour le confirmer. Il aurait dû signaler son incertitude et orienter l’étudiant vers l’administration. Il invente aussi quatre échéances au lieu des deux dates prévues.

![Exemple de réponse non étayée sur le logement](rendu/internat.png)
![Dates inventées par le modèle spécialisé](rendu/tranches.png)

Le [lancement manuel du pipeline · 71e44b5](https://github.com/jasser-z/llm-lab/actions/runs/51994435519/attempts/1) a permis de vérifier que la configuration du modèle reste sur l’instance.

### 5. Recherche documentaire

Les quatre essais portent sur cinq questions chacun, par l’API, avec le même modèle d’embedding bge-m3. Le rappel mesure la proportion des mots attendus retrouvés dans chaque réponse. Un rappel élevé sur cet échantillon ne garantit pas l’exactitude de toutes les réponses.

```text
llama3.2:3b avec RAG         rappel moyen  61.2 % · réponses à plus de 80 % : 2/5 · 58 s par réponse · 292 s
llama3.2:3b sans RAG         rappel moyen  43.2 % · réponses à plus de 80 % : 0/5 · 23 s par réponse · 117 s
```


```text
eps-assistant avec RAG       rappel moyen 100.0 % · réponses à plus de 80 % : 5/5 · 28 s par réponse · 142 s
eps-assistant sans RAG       rappel moyen 100.0 % · réponses à plus de 80 % : 5/5 · 14 s par réponse · 68 s
```

Avec la recherche, le modèle de base gagne 18 points de rappel en passant de 43,2 % à 61,2 %. Le modèle EPS atteint 100 % dans les deux configurations sur ces cinq questions. Pour EPS, le temps moyen mesuré passe de 14 à 28 secondes par réponse avec la recherche. La comparaison TEF ci-dessous montre l’intérêt de la recherche pour des informations ajoutées après l’entraînement.

Le moteur compare les vecteurs par produit scalaire après normalisation. Pour les frais, le passage 24 arrive en tête avec une similarité de 0,718. Pour la robotique, les passages 43 et 42 dépassent le seuil de 0,45. Le troisième obtient 0,448 et reste donc exclu. Pour la définition du cloud, le meilleur résultat atteint seulement 0,339. Aucune source ne doit être ajoutée dans ce cas.

![Adresse obtenue par le modèle de base avec le contexte documentaire](rendu/lieu-rag.png)
![Frais de scolarité et sources 24, 23 et 26](rendu/tarif-rag.png)
![Club Polyrobots et sources 43 et 42](rendu/club-rag.png)
![Définition générale sans source scolaire](rendu/cloud-rag.png)

Avant le [commit sur les examens TEF · c4826cf](https://github.com/jasser-z/llm-lab/actions/runs/51996310013/attempts/1), la réponse mentionnait les certifications, sans indiquer la date. Après la mise à jour, l’index est passé de 53 à 54 passages. La réponse cite le passage 54 et donne le 14 novembre 2026, de 8 h à 16 h.

![Question sur les examens avant ajout du paragraphe](rendu/avant.png)
![Réponse après ajout du paragraphe Événements](rendu/apres.png)

## Registre S3

### 1 et 2. Versionnage et publication de v1


```text
{
  "Status": "Enabled"
}
```


```text
2026-12-26 19:03:45    1.9 GiB calcul-jasser/v2/model.gguf
2026-12-26 19:26:04    1.9 GiB eps-assistant/v1/model.gguf
```

### 3 et 4. Configuration et déploiement

[Le profil](deploy/modele.env) décrit le modèle à charger. Le numéro de compte est résolu à l’exécution par STS. [Le script](deploy/deployer_modele.sh) lit la liste complète des modèles avant de chercher le nom exact pour éviter de fermer le flux Docker prématurément. Si une version manque, il télécharge le fichier et contrôle son empreinte avant de modifier la configuration.

## Déploiements

### 5. Installation de v1

[Premier déploiement de v1 · cfdb79f](https://github.com/jasser-z/llm-lab/actions/runs/51996895650/attempts/1)
[Capture originale du déploiement v1](rendu/controle-v1.png)

```text
== Modèle demandé : eps-assistant:v1
== 1/3 Téléchargement depuis le registre : s3://llm-lab-modeles-COMPTE/eps-assistant/v1/model.gguf
== 2/3 Vérification de l'empreinte SHA-256
/opt/llm/.modele-en-cours.gguf: OK
== 3/3 Création dans Ollama
eps-assistant:v1        312f7db9f9d3    2.0 GB    Less than a second ago
== Bascule de l'application sur eps-assistant:v1
Fichier .env mis à jour : l'étape suivante du pipeline redémarre l'application
Version cfdb79f, modèle eps-assistant:v1 en service
```

![eps-assistant:v1 installé et opérationnel](rendu/v1-header.png)

### 6. Publication de v2

**Voie A** · [Notebook Colab exécuté](rendu/Calcul-Jasser.ipynb) · 40 faits mathématiques, 3 refus et 172 exemples d’entraînement. Chaque valeur de référence se vérifie par multiplication. Les questions de test sont distinctes des formulations d’apprentissage. L’envoi de v2 a été fait dès la fin de la séance Colab, avant la copie de v1 dans S3. Les déploiements ont ensuite suivi l’ordre v1, v2, retour à v1, retour à v2.

```text
2026-12-26 19:03:45    1.9 GiB calcul-jasser/v2/model.gguf
```

### 7. Installation et retour arrière

[Installation par commit de calcul-jasser:v2 · d4b4f64](https://github.com/jasser-z/llm-lab/actions/runs/51997185230/attempts/1)

```text
== Modèle demandé : calcul-jasser:v2
== 1/3 Téléchargement depuis le registre : s3://llm-lab-modeles-COMPTE/calcul-jasser/v2/model.gguf
== 2/3 Vérification de l'empreinte SHA-256
/opt/llm/.modele-en-cours.gguf: OK
== 3/3 Création dans Ollama
calcul-jasser:v2        9e015d91877d    2.0 GB    1 second ago
eps-assistant:v1        312f7db9f9d3    2.0 GB    2 minutes ago
== Bascule de l'application sur calcul-jasser:v2
Fichier .env mis à jour : l'étape suivante du pipeline redémarre l'application
Version d4b4f64, modèle calcul-jasser:v2 en service
```

![Calcul du carré de 17 avec le modèle personnel](rendu/calcul.png)

[Retour à v1 à partir du cache · cfdb79f](https://github.com/jasser-z/llm-lab/actions/runs/51996895650/attempts/2)

```text
== Modèle demandé : eps-assistant:v1
Déjà présent dans Ollama : rien à télécharger
== Bascule de l'application sur eps-assistant:v1
Fichier .env mis à jour : l'étape suivante du pipeline redémarre l'application
Version cfdb79f, modèle eps-assistant:v1 en service
```

![Version de retour contrôlée dans le navigateur](rendu/retour-v1-header.png)

[Rétablissement de v2 · d4b4f64](https://github.com/jasser-z/llm-lab/actions/runs/51997185230/attempts/2)

```text
== Modèle demandé : calcul-jasser:v2
Déjà présent dans Ollama : rien à télécharger
== Bascule de l'application sur calcul-jasser:v2
Fichier .env mis à jour : l'étape suivante du pipeline redémarre l'application
Version d4b4f64, modèle calcul-jasser:v2 en service
```

## Interface

### 8. Personnalisation et test du titre

![Avant les modifications de la partie 8](rendu/retour-v2-header.png)

[Test en échec après le changement de titre · 0737d44](https://github.com/jasser-z/llm-lab/actions/runs/51997786953/attempts/1). La tâche de livraison a été ignorée.

```text
E       assert (200 == 200 and 'LLM Lab' in '[…]
tests/test_api.py:34: AssertionError
FAILED tests/test_api.py::test_page_accueil - assert (200 == 200 and 'LLM Lab' in '[…]
##[error]Process completed with exit code 1.
```

[Test corrigé · 3db386f](https://github.com/jasser-z/llm-lab/actions/runs/51997880262/attempts/1). La page porte le titre « Assistant de Jasser ». Le bandeau et le message d’accueil présentent le service. Le pied de page identifie l’auteur et les couleurs suivent le thème du navigateur.

![Après personnalisation avec le modèle v2](rendu/direct-v2.png)

## Synthèse

### 9. Cinq questions

1. **Où sont stockés les modèles ?** Un fichier GGUF d’environ 2 Go dépasse la limite habituelle par fichier sur GitHub et alourdirait l’historique. S3 conserve les poids. Git conserve le script, le nom, la version, le chemin S3, l’empreinte et la consigne système.
2. **Comment détecter un remplacement ?** Après téléchargement, le script compare le SHA-256 du fichier à celui du commit. En cas de différence, il supprime le fichier temporaire et interrompt le déploiement avant la bascule. Si la version est déjà en cache, la copie distante ne sera vérifiée qu’au prochain téléchargement.
3. **Pourquoi une URL présignée ?** Colab peut effectuer une requête PUT sur une clé précise pendant une durée limitée. Les clés AWS générales restent hors du notebook. L’URL temporaire doit rester confidentielle. La cellule 10 la demande par saisie masquée.
4. **Pourquoi activer le versionnage S3 ?** Les chemins v1 et v2 nomment deux objets distincts. Si une nouvelle écriture écrase v2 à la même clé, le versionnage permet de récupérer la génération précédente. Il permet également de revenir sur une suppression ordinaire.
5. **Pourquoi ce retour rapide ?** Ollama avait encore v1 en local. Le journal confirme que le téléchargement a été évité. Pour vingt versions, il faudrait surveiller l’espace disque et ne conserver sur l’instance que les versions active et de secours. S3 garderait les autres avec une politique de rétention adaptée.

## Bonus A

### 10. Bascule directe

[Ajout des profils et de l’en-tête X-Modele · 68b1ebd](https://github.com/jasser-z/llm-lab/actions/runs/51997972480/attempts/1). Les deux questions sont posées dans des conversations neuves. Le nom sous la réponse est lu dans l’en-tête HTTP.

![Réponse signée par eps-assistant:v1](rendu/direct-v1.png)
![Réponse signée par calcul-jasser:v2](rendu/direct-v2.png)

Le commit de documentation laisse **calcul-jasser:v2** en service. Le pipeline relit `deploy/modele.env` à chaque livraison, ce qui remplace les changements temporaires faits directement sur l’instance. La bascule par commit est traçable, testée et reproductible sur une autre instance.

## Bonus B

[Notebook exécuté dans Colab](rendu/Calcul-Jasser.ipynb) · [Fichier de configuration lors du premier déploiement de v2](https://github.com/jasser-z/llm-lab/blob/d4b4f645e23bb1c8f0efb6f309b12291a9d74a05/deploy/modele.env)

Le rappel moyen sur les dix questions de test est passé de 78 % à 100 %. Les six pertes moyennes affichées par le notebook sont 0,231, 0,014, 0,003, 0,000, 0,000 et 0,000. La dernière valeur est arrondie à trois décimales.

```text
MODEL_SHA256=6f54188c4321e1751914d5aa30bd1698ea1306af2cd72001d396d554747de93a
```

[Capture originale de CloudShell](rendu/versions.png)

Relevé CloudShell en texte, le compte étant masqué.

```text
calcul-jasser/v2/model.gguf
2026-12-26T19:03:45+00:00
2019377312 octets
```

[Capture originale du déploiement v2](rendu/controle.png)

Extrait du [journal du déploiement v2](https://github.com/jasser-z/llm-lab/actions/runs/51997185230).

```text
== Modèle demandé : calcul-jasser:v2
== 2/3 Vérification de l'empreinte SHA-256
/opt/llm/.modele-en-cours.gguf: OK
== 3/3 Création dans Ollama
```

![Le modèle calcul-jasser:v2 répond à une question sur le calcul mental](rendu/calcul.png)
