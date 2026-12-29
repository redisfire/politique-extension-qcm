# Politique de confidentialité — QCM pour MMPP · Remplissage automatique

**Éditeur :** J. Noyer  
**Contact :** noyerjoris@gmail.com  
**Dernière mise à jour :** 29/12/2026

Cette politique décrit les données traitées par l’extension **QCM pour MMPP · Remplissage automatique**, qui importe des QCM depuis des fichiers et préremplit les formulaires d’édition compatibles.

## Données traitées

L’extension traite, selon le fichier choisi par l’utilisateur :

- les PDF textuels, pour en extraire le contenu du QCM — sans OCR ;
- les documents DOCX, pour en extraire certains paragraphes ;
- les fichiers JSON compatibles, pour importer un QCM ;
- le texte des questions, propositions et corrections préparées. Le nom du fichier source peut aussi être conservé avec ces données.

L’extraction peut être imparfaite. Vérifiez le contenu avant de l’utiliser.

## Traitement et stockage
Les fichiers sont traités localement dans le navigateur. Les données du QCM sont conservées dans le stockage local de l’extension (`chrome.storage.local`) pour être retrouvées lors d’une prochaine ouverture. Le code examiné ne prévoit pas d’expiration automatique : les données peuvent rester présentes jusqu’à leur remplacement ou leur suppression via Chrome.

## Préremplissage du site

Après votre action, l’extension transmet les données choisies à la page d’édition QCM compatible ouverte, afin de remplir ses champs. Elle ne soumet pas le formulaire et ne l’enregistre pas à votre place. Si vous enregistrez ensuite le QCM, le site le traitera conformément à sa propre politique de confidentialité.

Les domaines prévus dans le code examiné sont `mmpp.fr` et `extranet.mmpp.fr`.

## Transmission et télémétrie

Les scripts propres à l’extension examinés ne montrent pas d’envoi des fichiers ou des données de QCM à l’éditeur, ni de mécanisme de télémétrie. Cette déclaration concerne le code examiné et doit être revérifiée si la version publiée diffère.

## Permissions

L’extension utilise :

- **`storage`**, pour conserver localement les données de QCM ;
- **`activeTab`**, pour interagir avec l’onglet actif lorsque vous lancez le préremplissage ;
- un accès aux pages d’édition QCM compatibles, pour y insérer les données.

## Contact et modifications

Pour toute question, contactez **noyerjoris@gmail.com**. Cette politique pourra être mise à jour si le fonctionnement de l’extension évolue.
