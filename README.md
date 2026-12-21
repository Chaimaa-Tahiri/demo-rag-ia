# Démo RAG : des documents qui répondent aux questions

**Démo en ligne : https://chaimaa-tahiri.github.io/demo-rag-ia/**

Le RAG (Retrieval-Augmented Generation, ou génération augmentée par la recherche) permet à une IA de répondre à partir des documents d'une entreprise plutôt que de ses connaissances générales. Avant de répondre, l'assistant va chercher les passages utiles, puis il cite ses sources. Ce projet personnel montre chaque étape sur la FAQ de Maison Solène, une boutique en ligne de cosmétiques fictive.

## Les 3 étapes, visibles à l'écran

1. **Découper** : chaque document est coupé en passages d'environ 70 mots.
2. **Chercher** : les passages sont classés par pertinence avec l'algorithme BM25 (le principe des moteurs de recherche). Les 4 meilleurs sont affichés avec leur score et les mots trouvés surlignés.
3. **Répondre** : la réponse s'appuie uniquement sur ces passages, avec des citations cliquables [1], [2] qui renvoient à la source.

## À essayer

- « Combien coûte la livraison en Belgique ? »
- « Puis-je renvoyer une crème déjà ouverte ? »
- « Vendez-vous du parfum ? » : l'information n'existe pas dans les documents, l'assistant le dit au lieu d'inventer.
- Ajoutez vos propres documents (texte collé ou fichier .txt / .md) : ils restent dans votre navigateur.

## Deux modes de réponse

- **Sur claude.ai** : Claude rédige la réponse à partir des passages trouvés, avec la consigne de ne rien inventer et de citer chaque source.
- **Sur GitHub Pages** : sans IA générative, la page renvoie les phrases les plus pertinentes des passages, avec leur source. La recherche est identique.

## Garde-fous

- Réponse uniquement à partir des documents fournis.
- Chaque information est reliée à sa source.
- Si aucun passage ne correspond, pas de réponse inventée.

## Données d'exemple

Maison Solène est une marque fictive. En entreprise, la base serait faite des vrais documents (FAQ, conditions de vente, procédures internes), et la recherche utiliserait souvent des embeddings en plus de BM25.

## Technique

Une page HTML, CSS et JavaScript, sans dépendance ni serveur.
