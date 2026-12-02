Internal Guider est un plugin N.I.N.A. d'autoguidage. Il propose les mêmes fonctionnalités que la plupart des logiciels de guidage, avec quelques fonctions supplémentaires : guidage adaptatif (les paramètres de guidage se mettent à jour durant le guidage), un mode mono-caméra pour entretenir un pseudo-guidage sans caméra de guidage, gestion des passages nuageux, etc...

La dernière version 0.3.5.0 est disponible ici : https://drive.google.com/file/d/1bjZRbkg-mgQCn6SLtM6hYLi0r8DpG-X1/view?usp=drive_link

Prérequis
- NINA 3.2 (la même version majeure que celle utilisée pour compiler le plugin).
- Une caméra de guidage reconnue par NINA (pilote natif ou ASCOM) et une monture connectée à NINA avec "pulse guide".

Installation
- L'installeur copie la DLL dans %LOCALAPPDATA%\NINA\Plugins\3.0.0\InternalGuider
- Fermez NINA avant d'installer (l'installeur le proposera sinon).
- Une mise à jour s'installe de la même façon : lancer le nouvel installeur remplace la DLL.

Vos réglages, calibrations, darks et journaux de guidage sont conservés dans
%LOCALAPPDATA%\NINA\InternalGuider : ils ne sont pas supprimés par une mise à jour.

Ceci est une version de test : merci de joindre le dernier journal de guidage
(%LOCALAPPDATA%\NINA\InternalGuider\Logs) et le journal de NINA lorsque vous signalez un problème.

Liste des fonctionnalité :

Guidage

Autoguidage intégré à NINA 3.2, sans PHD2
Guidage sur 1 à 6 étoiles, avec étoile de secours
Correcteur proportionnel avec agressivité, hystérésis et impulsion maximaleréglables par axe
Mouvement minimal réglable (pas de correction sous le bruit)
Correction intégrale en Dec contre les dérives constantes
Guidage Dec activable, sens Auto, Nord seul ou Sud seul
Compensation optionnelle du jeu en Dec
PEC logiciel : enregistrement de la courbe d'erreur périodique RA et anticipation, avecrecherche automatique de la phase
Mode IA : réglage automatique par rejeu du guidage sur le mouvement réel de l'étoile,avec vérification sur le ciel et retour automatique en arrière
Correction entre les poses : recalage du champ après chaque pose de lumière etmesure de la dérive, pour une caméra unique (non validée sur le ciel)
Pause automatique en cas de nuage, reprise au retour des étoiles
Dither compatible avec le séquenceur NINA

Calibration et monture

Calibration automatique des deux axes, avec diagnostic du jeu mécanique
Calibration mémorisée par côté du pilier
Retournement au méridien : calibration déduite de l'autre côté, inversion automatiquedu sens Dec, rattrapage rapide

Caméra et image

Caméras de guidage ASCOM ou natives NINA, gain et pose mémorisés par caméra
Caméra unique (guidage et imagerie sur la même caméra) : aperçu à partir des imagesde NINA
Bibliothèque de darks appliquée automatiquement, par pose et par gain
Gain automatique : le gain le plus élevé sans étoile saturée, à la demande ou aulancement
Aperçu en direct avec étoiles repérées, zoom et contraste
Choix de l'étoile à la souris ou automatique

Suivi de la qualité

Graphique RA/Dec en pixels ou secondes d'arc, RMS en direct
Graphique et RMS aussi dans l'onglet Guidage de NINA
Journal CSV de chaque guidage et journal des calibrations

Aide au réglage

Assistant de guidage : dérive, seeing, erreur périodique, alignement polaire, jeu enDec
Réglages suggérés applicables en un clic
Sauvegarde et chargement de la configuration complète dans un fichier
Mode simulation pour essayer le plugin sans ciel
