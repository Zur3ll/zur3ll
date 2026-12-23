# 🍺 T'DA Bot

![T'DA — Tango Delta Alpha, bot officiel · Airsoft, FPS, communauté](assets/banniere-tda.png)

**Bot Discord français tout-en-un, multi-serveurs.** Chaque serveur a ses propres réglages, et tout se configure avec une seule commande : `/config`.

[![Ajouter T'DA Bot](https://img.shields.io/badge/Ajouter%20T'DA%20Bot-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.com/oauth2/authorize?client_id=1561021606036504667&permissions=8&scope=bot+applications.commands)
[![Serveur support](https://img.shields.io/badge/Serveur%20support-2B2D31?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/DMF2hAPzBW)
[![Site tdabot.fr](https://img.shields.io/badge/Site%20tdabot.fr-2B2D31?style=for-the-badge&logo=googlechrome&logoColor=white)](https://tdabot.fr)
[![Conditions et confidentialité](https://img.shields.io/badge/CGU%20%26%20confidentialit%C3%A9-2B2D31?style=for-the-badge)](https://tdabot.fr/cgu)

![Version](https://img.shields.io/badge/version-1.75.1-blue) ![Site](https://img.shields.io/badge/site-1.39.0-blueviolet) ![Modules](https://img.shields.io/badge/modules-43-orange) ![Commandes](https://img.shields.io/badge/commandes-62-green) ![Langue](https://img.shields.io/badge/langues-fran%C3%A7ais%20%7C%20anglais-lightgrey)

## 🆕 Dernières nouveautés

- 🧪 **v1.74.0 à v1.75.1 — Avant-première et forums plus rapides** : n'importe quel module du bot (giveaways, tickets, forums…) peut être réservé en avant-première aux serveurs partenaires, puis rouvert à tout le monde, et la liste des modules est proposée sur le site et avec `/partenaires fonction` (site v1.39.0). L'assistant des forums pose les questions par groupes de 5 sans mélanger les thèmes, et un bouton « Valider les modifications » permet de modifier sa présentation sans aller jusqu'au bout.
- 💬 **v1.73.0 à v1.73.3 — Forums** : à chaque nouveau post d'un forum, le bot propose un bouton « Remplir ma présentation ». Un assistant pose les questions une à une, classées par thèmes si tu veux (jusqu'à 100 par forum), puis publie les réponses mises en forme dans le post, et chacun peut ensuite modifier sa présentation. Les réponses ne sont gardées nulle part ailleurs que dans le post. Tout se règle sur le [dashboard](https://tdabot.fr/dashboard), onglet 💬 Forums (site v1.38.0 à v1.38.2), et le créateur peut les ouvrir en avant-première aux partenaires.
- 🤝 **v1.71.0 à v1.72.2 — Partenaires** : une page publique [tdabot.fr/partenaires](https://tdabot.fr/partenaires) présente les serveurs partenaires, les personnes partenaires (seulement celles qui sont nommées), les services partenaires hors Discord (logo, description et lien), les avantages et les règles. Les droits des partenaires sont vérifiés en direct grâce à un rôle sur le serveur du créateur, ils peuvent recevoir les nouveautés en avance, et les avantages sont gratuits. Le lien « Partenaires » est maintenant dans le menu du site (site v1.36.1 à v1.37.1).
- 📨 **v1.70.2 — Qui a invité, en plus fiable** : le bot retrouve plus souvent qui a invité un nouveau membre, même quand deux personnes arrivent en même temps.
- 🔄 **v1.70.1 — Liste des serveurs du dashboard** : le [dashboard](https://tdabot.fr/dashboard) ne propose plus les serveurs que tu as quittés ou que tu ne gères plus, et le lien « 🔄 Actualiser mes serveurs » relit ta liste sur Discord (site v1.35.1).
- 🧑‍✈️ **v1.70.0 — Suivi du staff** : le nouvel onglet Équipe du [dashboard](https://tdabot.fr/dashboard) classe le staff sur 7, 30 ou 90 jours, avec pour chacun les messages, le vocal, les jours actifs, les commandes utilisées, les sanctions données et les tickets pris et fermés (temps de réponse et de traitement). Il est réservé aux gestionnaires du serveur (site v1.35.0).
- 🌍 **v1.69.0 — Parties d'airsoft publiques** : à la publication, choisis une partie privée (ton serveur) ou publique, envoyée à tous les serveurs qui reçoivent les parties externes après validation du créateur du bot. Les inscriptions sont communes. Pour recevoir celles des autres serveurs, active l'option dans `/config` ou sur le [dashboard](https://tdabot.fr/dashboard). Le compteur « Parties créées » est corrigé et peut être remis à 0 (site v1.34.0).
- 🎵 **v1.68.0 — Lives TikTok (bêta) et annonces de boost** : le bot annonce les lives des comptes TikTok que tu suis, à régler depuis le [dashboard](https://tdabot.fr/dashboard), `/config` ou `/tiktok`. Quand un membre booste le serveur, un message à ton image le remercie (titre, couleur et image au choix). Côté site (v1.33.0 et v1.33.1), les deux se règlent dans « Annonces et réseaux », et l'aperçu des annonces affiche la mise en forme Discord.
- 📊 **v1.67.0 — Statistiques sur la fiche d'un membre** : dans l'onglet Membres du [dashboard](https://tdabot.fr/dashboard), la fiche de chaque membre montre ses messages, son temps en vocal, ses jours actifs et son rang sur 7, 30 et 90 jours, avec une courbe et ses salons préférés (site v1.32.0, qui met aussi à jour les guides PDF).
- 📣 **v1.66.0 — Annonces personnalisées et signalements** : compose sur le [dashboard](https://tdabot.fr/dashboard) un message soigné (titre, couleur, images, champs, boutons, mention) avec un aperçu en direct, publie-le dans le salon de ton choix et modifie-le ensuite (site v1.31.0 et v1.31.1, avec un bouton « 📣 Annonces » sur la page du serveur). Tout le monde peut maintenant utiliser `/blacklist` pour signaler une personne avec une raison et une preuve, et le créateur du bot examine la demande. Les formulaires des serveurs de jeu fonctionnent de nouveau sur le site.
- 🚨 **v1.65.0 — Incidents de l'hébergeur** : le bot vérifie toutes les 5 minutes si son hébergeur a un incident en cours, et le site peut afficher un bandeau « Incident en cours » sur toutes les pages (site v1.30.0). Tu sais tout de suite pourquoi le bot ne répond pas.
- ♻️ **v1.64.0 — Restaurer depuis les logs** : un bouton « Restaurer » apparaît sous les salons, rôles, événements et emojis supprimés, les salons et rôles modifiés, les permissions, les rôles d'un membre, les bans et les exclusions. Le bot résume ce qui va se passer, puis tu valides ou annules. Il faut la permission Discord correspondante, et personne ne peut rendre des droits qu'il n'a pas.
- 🎮 **v1.63.0 — Serveurs de jeu** : ajoute tes serveurs Minecraft (Java et Bedrock), FiveM, RedM ou jeux Steam depuis le [dashboard](https://tdabot.fr/dashboard). Le bot publie leur statut dans un salon et le met à jour en direct (état, joueurs, IP, port). Le staff est prévenu quand un serveur tombe, répond lentement ou revient, avec un mode maintenance pour couper les alertes.
- 📘 **Site v1.29.0 — Guides d'utilisation** : le guide du bot et le guide du staff se téléchargent en PDF depuis le bas de chaque page de [tdabot.fr](https://tdabot.fr).
- 🏆 **v1.60.0 à v1.62.0 — Compétitions** : organise des tournois de jeux vidéo, des compétitions d'airsoft et des concours depuis le [dashboard](https://tdabot.fr/dashboard). Élimination directe, double élimination, poules + phase finale ou championnat, en solo ou en équipes jusqu'à 10. Inscriptions par boutons ou depuis le profil, scores confirmés par les deux équipes, concours photo ou clip avec votes ❤️ (l'image s'envoie directement, sur le site ou en MP au bot, et ses données GPS sont retirées), récompenses par place (rôle, T'Coins, XP, code cadeau ou récompense de ton choix, comme un mois de VIP ou une réplique), case 18+ et compétitions avec un serveur partenaire. Chaque compétition a sa page publique sur [tdabot.fr/competitions](https://tdabot.fr/competitions).
- 🧰 **v1.59.0 — Les outils de chaque module sur le site** : convocations, parties, giveaways (fin précise, conditions, rôle des gagnants), suggestions, bump de la pub, musique et lien de support se gèrent sur la page de leur module. Depuis ton profil, tu t'inscris aux parties, réponds aux convocations et déclares tes absences. Les bilans des statistiques peuvent être journaliers, hebdomadaires ou mensuels, et l'assistant IA est limité à 50 questions par jour.
- 🎟️ **v1.58.0 — Codes cadeaux** : crée tes propres codes (ex. TAVERNE-2026) à cacher dans une vidéo, un live ou une affiche, et les membres les tapent avec `/code`, même en MP. Chaque code peut donner des T'Coins, de l'XP, un rôle, un article de la boutique ou un message, avec un nombre d'utilisations, une date de fin, une fois par personne ou réservé aux majeurs vérifiés. Gère-les sur le [dashboard](https://tdabot.fr/dashboard) (onglet 🎟️ Codes) ou avec `/codes`. Le créateur peut aussi lancer des codes valables sur tous les serveurs, avec un lot envoyé en MP : gardez l'œil ouvert !
- 🎯 **v1.57.0 et v1.57.1 — Parties d'airsoft réservées aux 18 ans et plus** : créer une partie, s'inscrire (liste d'attente comprise) ou répondre « Peut-être » demande maintenant l'âge vérifié, sur tous les serveurs. C'est la même vérification que pour l'assistant IA, à faire une seule fois depuis ton profil sur [tdabot.fr](https://tdabot.fr/dashboard). « Je ne viens pas » reste libre. Le graphique des heures les plus actives se remplit de nouveau, et le bilan hebdomadaire part bien le lundi à 9 h. Côté site (v1.22.0 à v1.23.0), la page Statut gère mieux les coupures.
- 🔞 **v1.56.0 — Vérification d'âge pour l'assistant IA** : l'assistant est réservé aux 18 ans et plus, et l'âge se vérifie maintenant avec la carte d'identité, envoyée depuis ton profil sur [tdabot.fr](https://tdabot.fr/dashboard). Le créateur du bot vérifie et tu reçois la réponse en MP. Les photos sont chiffrées, vues seulement par le créateur, et supprimées dès sa réponse ou au bout de 7 jours : seul le résultat est gardé.
- 📨 **v1.55.0 — Qui l'a invité** : le message d'arrivée peut afficher « Invité par @… », et le message de départ « Avait été invité par @… ». Une case pour chacun sur le [dashboard](https://tdabot.fr/dashboard) → Arrivées et départs, ou la variable `{inviter}` dans le texte. La personne qui a invité n'est pas notifiée.
- 🏷️ **v1.54.0 et v1.54.1 — Préfixe de pseudo du staff** : sur le [dashboard](https://tdabot.fr/dashboard) → Staff, choisis un préfixe pour chaque rôle du staff (ex. 「T」 pour Taverner). Le bot l'ajoute tout seul devant le pseudo, le remet si le membre se renomme, le change avec son rôle et le retire s'il quitte le staff.
- 👥 **v1.53.0 et v1.53.1 — Tous les membres sur le site** : la page Membres du [dashboard](https://tdabot.fr/dashboard) n'affichait que les 24 dernières arrivées. Un bouton « Afficher 24 de plus » charge maintenant la suite jusqu'au dernier membre, et les bots ont leur propre bloc, séparé des membres.
- 🔐 **Site v1.17.0 à v1.19.2 — Un site plus sûr** : [tdabot.fr](https://tdabot.fr) est mieux protégé : en-têtes de sécurité, scripts non autorisés bloqués, pages privées jamais indexées ni gardées en cache, et blocage des adresses abusives renforcé.
- ⭐ **v1.52.1 — Salons vocaux sans XP** : les salons vocaux peuvent maintenant être choisis dans « Salons sans XP » sur le site, et ils ne donnent vraiment plus d'XP.
- 🚫 **v1.52.0 — Filtre de mots interdits plus malin** : une liste par défaut de 200 insultes, termes haineux et acronymes, en français et en anglais, est activée d'office (et désactivable). Le filtre reconnaît aussi les fautes, l'écriture phonétique, les chiffres et symboles à la place des lettres, les lettres répétées ou espacées, les mots collés et les lettres stylées. Une liste de mots autorisés évite les erreurs, sur le [site](https://tdabot.fr) ou dans `/config` → Modération.
- 🎮 **v1.51.0 — Jeux gratuits par boutique** : choisis un salon et un rôle mentionné différents pour Epic Games, Steam et GOG, depuis le [dashboard](https://tdabot.fr/dashboard). Laissés vides, ils reprennent le salon et le rôle généraux.
- 📊 **v1.50.0 — Statistiques du serveur sur le site** : dans le [dashboard](https://tdabot.fr/dashboard), l'onglet 📊 Stats montre ton serveur en direct (mis à jour toutes les 15 secondes) et sur 7, 30 ou 90 jours : membres, vocal, boosts, courbes des messages, des arrivées et des départs, heures et jours les plus actifs, salons, membres les plus actifs, modération, tickets, répartition des rôles, top XP et top argent.
- 🏷️ **v1.49.0 — Panneaux de rôles sur le site** : dans le [dashboard](https://tdabot.fr/dashboard), module Rôles-réactions, crée un panneau en une fois (salon, titre, texte, couleur, image, boutons ou réactions, choix unique) avec tous ses rôles, et vois le résultat en direct avant de publier. Les panneaux déjà publiés, même ceux faits avec `/roles`, se modifient au même endroit. Les boutons peuvent aussi être gris, bleus, verts ou rouges.
- 👥 **v1.48.0 — Membres et animations sur le site** : dans le [dashboard](https://tdabot.fr/dashboard), cherche un membre et ouvre sa fiche (casier, indice de confiance, rôles). Tu peux l'avertir, l'exclure, l'expulser, le bannir ou le débannir, changer son pseudo, gérer ses rôles, son XP et son argent, ou ajouter une note privée. Tu peux aussi lancer un giveaway, un sondage ou une partie d'airsoft avec toutes les options des commandes. Chaque action demande la même permission Discord que sa commande.
- 👤 **v1.47.0 et v1.47.1 — Ton profil sur le site** : clique sur ton pseudo dans le dashboard pour voir tes infos Discord, tes serveurs et tes rôles, ton indice de confiance avec le barème, ton anniversaire (privé, partout ou sur les serveurs choisis) et tes données (téléchargement, demande de suppression).
- 🛡️ **v1.46.0 — Indice de confiance** : chaque membre a un indice sur 100, calculé à partir de ses sanctions et de la modération automatique des 12 derniers mois sur tous les serveurs du bot. Il s'affiche dans les logs d'arrivée, et `/utilisateur` montre le détail. C'est une aide pour le staff : le bot ne sanctionne jamais tout seul.
- 🚫 **v1.45.0 — Blacklist** : en cas d'abus, le créateur du bot peut blacklister un compte. Le bot ignore alors ses commandes, boutons et réactions, et il ne peut plus se connecter au site. La personne est prévenue en MP avec la raison, tout comme les gestionnaires des serveurs où elle est.
- 🎛️ **v1.43.0 et v1.44.0 — Nouveau dashboard** : barre de catégories à gauche, chiffres clés du serveur, recherche d'un module, interrupteur pour activer ou désactiver chaque module en un clic, et aperçu en direct de tes messages comme sur Discord. La connexion reste active 30 jours, et quand le créateur te répond dans le tchat, le bot te prévient en MP.
- 🔞 **v1.42.0 — Assistant IA réservé aux 18 ans et plus** : avant sa première question, chaque membre est prévenu qu'il parle à une IA et confirme son âge d'un bouton. Chaque serveur peut aussi réserver l'assistant à certains rôles.
- 💬 **v1.41.0 — Tchat avec le créateur** : depuis la page d'un serveur que tu gères sur le [dashboard](https://tdabot.fr/dashboard), écris directement au créateur du bot et retrouve ses réponses dans la conversation. Supprimer tes données avec `/mes-donnees` efface aussi ton compte du dashboard et tes conversations sur le site.
- ✏️ **v1.36.0 à v1.40.0 — Tout se règle depuis le dashboard** : sur [tdabot.fr/dashboard](https://tdabot.fr/dashboard), **tous les modules** du bot se règlent maintenant depuis le site, comme avec `/config` : arrivées, réseaux sociaux, niveaux, économie, modération, logs, staff, tickets, parties, giveaways, lives Twitch, YouTube, musique, assistant IA, statistiques… La **boutique** aussi : ajoute, modifie ou retire des articles (prix, rôle, stock, lien, image) et envoie son panneau dans un salon. Depuis la v1.40.0, tu écris aussi ton **règlement** (sections à réordonner, mis à jour tout seul une fois envoyé), tes **fiches du staff**, tes **types de tickets** avec leurs formulaires, ta **pub interserveur** et tes **compteurs**, et tu envoies les panneaux (absences, suggestions, tickets, règlement) dans un salon. La langue du bot se choisit en haut de la page. Le bot vérifie chaque modification (droit « Gérer le serveur », salons, rôles) et le site dit quoi corriger si une valeur ne va pas.
- 🎟️ **v1.39.0 — Tirage de Noël** : le 24 décembre, la case du calendrier de l'Avent donne un code personnel. Avec `/code`, le membre s'inscrit au tirage jusqu'à 23 h 59. À la date choisie, le bot tire les gagnants, les annonce et leur envoie un MP pour choisir leur carte cadeau. Les 24 cases (argent, rôle, message), la date du tirage, le nombre de gagnants et le lot se règlent sur le site.
- ✉️ **v1.35.0 — Contact, nouveautés et maintenance** : le site a un formulaire de [contact](https://tdabot.fr/contact) qui arrive directement au créateur, une page [Nouveautés](https://tdabot.fr/nouveautes) avec l'historique de toutes les mises à jour, et un bandeau qui prévient des maintenances. Nouveau menu, pied de page avec les mentions légales, et la session du dashboard se ferme après 10 minutes d'inactivité.
- 🖥️ **v1.34.0 à v1.34.2 — Le dashboard ouvre ses portes** : connecte-toi avec Discord sur [tdabot.fr/dashboard](https://tdabot.fr/dashboard) pour voir tes serveurs et un résumé de tous les réglages du bot. Le bot vérifie lui-même que tu as le droit « Gérer le serveur ». La page Statut affiche aussi le motif de chaque coupure (mise à jour, maintenance, redémarrage ou incident).
- 🌐 **v1.33.0 — T'DA Bot a son site** : [tdabot.fr](https://tdabot.fr) présente le bot et ses CGU en français et en anglais, avec son statut en direct : en ligne ou non, version, serveurs, membres, latence et disponibilité sur 90 jours. Un bouton **Site** apparaît dans le message de présentation du bot.
- 📢 **v1.32.9 — Notes de mise à jour publiques** : avec la nouvelle option `publier` de `/nouveautes`, le staff peut poster une note de mise à jour dans le salon, visible par tout le monde. Sans elle, la note reste visible seulement par toi.
- 🌐 **v1.32.8 et v1.32.9 — 25 réseaux sociaux, boutons perso et fiche contact** : le panneau des réseaux accepte maintenant 25 réseaux au lieu de 8 : Twitch, Kick, Snapchat, Threads, Bluesky, Reddit, LinkedIn, WhatsApp, Telegram, Steam, Spotify, Ko-fi, Tipeee, Patreon, Linktree et d'autres. Un simple @pseudo suffit pour la plupart, et seuls les réseaux remplis s'affichent. Dans `/config`, ils sont rangés en 6 groupes. Tu peux aussi ajouter jusqu'à 10 boutons personnalisés avec l'émoji, le texte et le lien de ton choix (réservation, règlement, site d'un partenaire…), et un bouton « Contact » qui ouvre une fiche privée avec ton e-mail, ton téléphone, ton adresse et les infos de ton choix. Une adresse e-mail tapée à la place d'un lien est maintenant refusée avec un message clair.
- 📊 **v1.32.7 — Statut du bot élargi** : le statut de T'DA affiche maintenant les membres et les personnes en ligne de tous les serveurs où il est présent, mis à jour toutes les 2 minutes.
- 🌍 **v1.32.0 à v1.32.6 — T'DA parle anglais** : tout le bot est maintenant en français et en anglais : réponses, boutons, panneaux, `/config`, logs, messages privés, dates et messages par défaut. Il reste en français par défaut, suit la langue principale d'un serveur communauté, et le staff peut choisir avec `/language`. Les commandes ont aussi un nom anglais (`/money`, `/shop`, `/help`…) pour ceux dont Discord est en anglais, et les notes de mise à jour comme les annonces automatiques partent dans la langue de chaque serveur. Même la présentation du bot à son arrivée est bilingue, en deux cadres de même largeur.
- 🧭 **v1.31.0 — Gestion du staff** : un nouveau module pour organiser ton équipe. Choisis tes grades et tes équipes dans `/config` → Staff, puis `/staff organigramme`, `/staff liste` et `/staff profil` montrent qui encadre qui et la fiche de chacun. Arrivées, promotions, équipes et départs se gèrent avec `/staff`, et tout est noté dans le journal du staff. Personne ne peut modifier sa propre fiche ni celle d'un grade égal ou supérieur. `/convocation staff` peut maintenant convoquer une équipe ou un grade entier.
- 🛒 **v1.30.4 — Boutique en vitrine** : avec `/boutique panneau`, le staff affiche toute la boutique dans un salon, avec un bouton 🛒 Commander sous chaque article. Le membre voit le prix et son solde, confirme, et c'est acheté. Le panneau se met à jour tout seul quand un article change ou est épuisé.
- 📦 **v1.30.2 et v1.30.3 — Archives des tickets** : un ticket fermé peut maintenant être 📦 archivé (bouton ou `/ticket archiver`). Il part dans la catégorie des archives choisie dans `/config` → Tickets, et passe en lecture seule : plus personne ne peut y écrire ni le réouvrir. Le staff peut toujours le transcrire ou le supprimer. L'archivage est aussi plus fiable : le bot garde ses droits sur le salon et prévient clairement si quelque chose bloque.
- 📋 **v1.30.0 et v1.30.1 — Convocations** : `/convocation staff` ou `/convocation generale` convoque des membres (réunion, entretien, partie…), un par un ou tout un rôle d'un clic. En public (message dans un salon + MP) ou en privé (MP seulement). Chacun répond ✅ Reçu ou Indisponible avec son motif et une autre disponibilité, et la liste des réponses se met à jour en direct. Les convocations générales ont leur propre salon.
- 💡 **v1.29.5 et v1.29.6 — Boîte à idées mieux rangée** : un bouton 🗑️ Supprimer, réservé au staff, efface une suggestion avec ses votes et son fil de discussion, après confirmation. Et quand le staff accepte ou refuse une idée, le panneau « Proposer une idée » redescend tout en bas du salon, toujours facile à trouver.
- 🎫 **v1.29.4 — Tickets fermés, pas supprimés** : fermer un ticket ne l'efface plus. Le membre n'y a plus accès, et le staff peut 🔓 le réouvrir, 📝 le transcrire (dans les logs et en MP à l'auteur) ou 🗑️ le supprimer. Un ticket n'est jamais supprimé sans être transcrit d'abord.
- 🙈 **v1.29.3 — Logs plus propres** : choisis des salons ignorés dans `/config` → Logs. Leurs messages, leur vocal et leurs modifications ne sont plus journalisés (une catégorie ignorée couvre tous ses salons). Et les compteurs du bot ne remplissent plus les logs à chaque mise à jour.
- 🎭 **v1.29.1 et v1.29.2 — Rôles réservés** : un rôle du panneau de rôles-réactions peut être réservé aux membres qui ont déjà d'autres rôles, jusqu'à 5. Tu choisis si un seul de ces rôles suffit ou s'il les faut tous. Sans le bon rôle, le membre est poliment refusé. Réglage avec `/roles ajouter` ou `/roles condition`.
- 📻 **v1.29.0 — Canal radio avec le créateur** : en message privé avec le bot, `/parler-au-createur` ouvre un canal radio. Tes messages sont transmis au créateur (📡 = bien reçu) et ses réponses t'arrivent au même endroit. Finis par « à vous » quand tu attends une réponse, et par « terminé » pour clôturer. Le canal se ferme tout seul après 48 h sans message, et rien n'est enregistré.
- 🐛 **v1.28.1 — `/bug` et `/suggestion` en message privé** : tu peux maintenant les utiliser directement en MP avec le bot.
- 🧹 **v1.28.0 — `/purge` pour vider un salon** : « Tout » recrée le salon à l'identique (nom, sujet, permissions, place) et efface absolument tous les messages, même les épinglés. « Messages récents » supprime jusqu'à 5 000 messages de moins de 14 jours sans toucher au salon. Un bouton de confirmation est toujours demandé avant d'agir.
- ⚙️ **v1.27.0 — Logs des réglages du bot** : chaque changement fait dans `/config` est publié dans les logs, avec qui l'a fait, quel réglage et la valeur avant → après (ex : « 💰 Économie › réponses éphémères : ❌ non → ✅ oui »). À activer dans `/config` → Logs.
- 💰 **v1.26.3 — Économie publique ou discrète** : choisis dans `/config` → Économie si les réponses de `/argent` et `/boutique voir` sont visibles par tous ou seulement par le membre. Les dons entre membres restent publics, pour que le bénéficiaire soit prévenu.
- 🎄 **v1.26.2 — Calendrier de l'Avent discret** : en ouvrant une case, tu découvres ta récompense dans un message visible par toi seul. Plus d'annonce dans le salon, qui reste propre.
- 🖼️ **v1.26.1 — La bannière de T'DA** : « Tango Delta Alpha » s'affiche en grand dans le message de présentation du bot, sur le serveur et en message privé.
- 📻 **v1.26.0 — T'DA parle comme à la radio !** « ✅ **Reçu.** » devant les confirmations, « ❌ **Négatif.** » devant les erreurs, et les annonces (niveaux, giveaways, alertes de raid, lives, anniversaires…) sont réécrites avec sa voix. L'assistant IA devient T'DA lui aussi. Les textes personnalisés par ton serveur ne changent pas.
- 📋 **v1.25.1 — Présentation plus lisible** : dans le message d'accueil du bot, les modules sont regroupés dans un seul bloc, avec une ligne par catégorie.
- 📻 **v1.25.0 — Voici T'DA, la mascotte !** Quand tu ajoutes le bot, T'DA se présente aussi en message privé, avec les premiers pas et tous les modules.
- 📣 **v1.24.3 — Un salon par genre de pub** : choisis un salon différent pour chaque genre de pub interserveur (par exemple #pub-airsoft et #pub-gaming). Sans salon à part, les pubs arrivent dans le salon principal. Réglage dans `/config` → Publicité interserveur → 📍 Salons.
- 🔗 **v1.24.2 — Invitations autorisées par salon** : l'anti-invitations laisse passer les liens dans les salons que tu choisis (partenariats, pub…) et dans leurs fils. Réglage dans `/config` → Protection.
- ❤️ **v1.24.1 — « Je t'aime » partout** : le bot le repère n'importe où dans un message et sous toutes ses formes (jtm, JE T'AIIIME, j3 t41m3, i love you…). Et si tu lui dis « je t'aime pas »… il le prend mal 😢
- 🤖 **v1.24.0 — Sanctions en langage naturel** : demande simplement à l'assistant « @TDA Bot mute @Pierre 10 min pour spam ». Il vérifie tes permissions, prépare la sanction et tu confirmes avec un bouton. Avertissement, mute, expulsion et bannissement sont enregistrés dans le casier.
- 💬 **v1.23.1 — Assistant plus malin** : il peut relire les 15 derniers messages du salon pour comprendre la discussion (option à activer), et il reconnaît son créateur sans se laisser avoir par les imitateurs.
- 📈 **v1.23.0 — Statistiques avec graphiques** : `/stats` montre l'activité du serveur (messages, vocal, membres actifs, arrivées et départs), les classements, les salons et les heures les plus actives, sur 7, 30 ou 90 jours. Un bilan de la semaine est publié tout seul le lundi, et `/stats masquer` permet de ne pas être compté.
- 🎥 **v1.22.0 — Rôle « en live »** : les membres qui streament sur Discord reçoivent automatiquement un rôle, retiré à la fin du live. Parfait pour mettre les streamers du serveur en avant dans la liste des membres !
- 🛠️ **v1.21.3 — Dépannage sans blocage** : le créateur du bot n'est plus visé par les sanctions, la protection automatique et les délais d'attente du bot. Il peut donc intervenir et dépanner ton serveur à tout moment. Les administrateurs gardent tous les outils de Discord.
- 🎂 **v1.21.2 — Anniversaires partagés** : avec l'option `partout`, ton anniversaire est souhaité sur tous tes serveurs, sans le réenregistrer. Ton âge n'est jamais partagé.
- 📣 **Publicité interserveur** : ta pub diffusée sur les serveurs partenaires, selon leurs genres (communautaire, gaming, airsoft)
- 🌐 **Réseaux sociaux** : un panneau avec un bouton par réseau (25 réseaux : Instagram, TikTok, YouTube, Twitch, Snapchat, Discord, Ko-fi, avis Google…)
- 💤 **Système AFK** : les membres inactifs en vocal sont déplacés dans le salon AFK, et reviennent tout seuls
- 🎁 **QR codes de récompense** : des T'Coins à gagner en scannant un code, par exemple à la fin d'une partie
- 💡 **Boîte à idées** : les membres proposent, votent et reçoivent la réponse du staff
- 📺 **Annonces YouTube** : les nouvelles vidéos et Shorts annoncés automatiquement

## ✨ Fonctionnalités

Les modules sont rangés comme dans `/config`, en 4 catégories. Chacun s'active ou se désactive avec un bouton ON/OFF.

### 🛡️ Modération et sécurité

| Module | Ce qu'il fait |
|---|---|
| 🛡️ **Protection** | Anti-raid, anti-invitations avec salons autorisés, verrouillage du serveur, bilan de sécurité hebdomadaire noté sur 100 |
| 🔨 **Modération** | `/warn`, `/mute`, `/kick`, `/ban` temporaire, `/clear`, `/purge`… casier des sanctions et échelle automatique |
| 🛡️ **Indice de confiance** | Note sur 100 de chaque membre selon ses sanctions sur tous les serveurs du bot, affichée à l'arrivée et avec `/utilisateur` |
| 🚫 **Mots interdits** | Liste par défaut de 200 mots et mots de ton choix, reconnus même mal écrits ou déguisés, avec une liste de mots autorisés |
| 📜 **Logs** | Messages, membres, rôles, invitations, AutoMod, vocal… et chaque changement fait dans `/config`, avec des salons ignorés au choix, et bouton « Restaurer » pour annuler une suppression, une modification, un ban ou une exclusion |
| 📖 **Règlement** | Règlement en sections, validé par un bouton qui donne un rôle |
| 🎫 **Tickets** | Tickets par sujet avec formulaires, prise en charge, priorité, ajout de membres, réouverture, transcription et archives en lecture seule |
| 💬 **Forums** | Assistant de présentation dans les posts d'un forum : questions une à une, classées par thèmes, réponses mises en forme et modifiables ensuite |
| 📅 **Absences du staff** | Formulaire d'absence, validation par les responsables, retour annoncé |
| 🧭 **Gestion du staff** | Grades, équipes, organigramme, fiches de chacun, arrivées, promotions et départs avec journal, préfixe de pseudo par rôle |
| 🧑‍✈️ **Suivi du staff** | Classement et activité de chaque membre du staff : commandes, sanctions, tickets et temps de réponse, visible par les gestionnaires sur le dashboard |
| 📋 **Convocations** | Convoquer le staff ou les membres, en public ou en MP, réponses Reçu / Indisponible suivies en direct |

### 🎉 Communauté et animation

| Module | Ce qu'il fait |
|---|---|
| 👋 **Arrivées & départs** | Messages de bienvenue et d'au revoir personnalisables, avec qui a invité le membre |
| 🚀 **Annonces de boost** | Message personnalisé (titre, couleur, image) quand un membre booste le serveur |
| 🎭 **Rôles-réactions** | Rôles avec réactions ou boutons de couleur, réservables aux membres qui ont déjà certains rôles, à créer et modifier aussi depuis le site |
| 🎉 **Giveaways** | Lancer, terminer, relancer : ils continuent même après un redémarrage |
| 🎯 **Parties d'airsoft** | Inscriptions par boutons, liste d'attente, rappels en MP, validation par le staff, lien de billetterie, parties privées ou publiques partagées entre serveurs, réservées aux 18 ans et plus (âge vérifié) |
| 💰 **Économie** | Monnaie « T'Coins », travail, classement, boutique avec liens, images et panneau « Commander », réponses publiques ou discrètes |
| 🎁 **Codes cadeaux et QR codes** | Codes à taper avec `/code` (T'Coins, XP, rôle, article, message) avec limites et 18+, et QR codes qui donnent des T'Coins |
| ⭐ **Niveaux et XP** | XP en discutant et en vocal, rôles débloqués, T'Coins à chaque niveau |
| 🎂 **Anniversaires** | Annonce le jour J et rôle d'anniversaire, sur un seul serveur ou sur tous tes serveurs |
| 🎄 **Calendrier de l'Avent** | Une case par jour du 1er au 24 décembre, récompense visible par toi seul, et tirage de Noël avec cartes cadeaux à gagner |
| 📊 **Sondages** | Jusqu'à 10 choix, vote anonyme par boutons, résultats en direct |
| 🏆 **Compétitions** | Tournois, compétitions d'airsoft et concours : arbre ou poules, équipes, scores, votes, récompenses et page publique |
| 💡 **Boîte à idées** | Idées des membres, votes 👍 / 👎, fil de discussion, réponse du staff en MP, suppression par le staff |

### 📢 Annonces et réseaux

| Module | Ce qu'il fait |
|---|---|
| 🟣 **Lives Twitch** | Annonce automatique quand un streamer passe en live, rôle « en live » pour les membres qui streament |
| 🎵 **Lives TikTok (bêta)** | Annonce automatique quand un compte TikTok suivi passe en live |
| 📺 **Annonces YouTube** | Nouvelles vidéos et Shorts annoncés avec le lecteur intégré |
| 🌐 **Réseaux sociaux** | Panneau avec un bouton par réseau (25 au choix), jusqu'à 10 boutons personnalisés et une fiche contact, mis à jour tout seul |
| 📣 **Annonces personnalisées** | Messages soignés composés sur le site (titre, couleur, images, champs, boutons, mention) avec aperçu en direct, publiés dans le salon de ton choix et modifiables ensuite |
| 📣 **Publicité interserveur** | `/pub` : ta pub diffusée chez les partenaires, validée avant publication, un salon par genre si tu veux |
| 🤝 **Partenaires** | Serveurs, personnes et services partenaires sur une page publique du site, avec des droits vérifiés en direct par un rôle et des nouveautés en avance |
| 🎮 **Jeux gratuits** | Jeux offerts sur Epic Games, Steam et GOG, avec un salon et un rôle par boutique |
| 🖥️ **Serveurs de jeu** | Statut en direct de tes serveurs Minecraft, FiveM, RedM ou Steam (état, joueurs, IP, port), alertes au staff en cas de panne et mode maintenance |

### 🔊 Vocal, musique et outils

| Module | Ce qu'il fait |
|---|---|
| 🔊 **Salons vocaux temporaires** | Chacun crée son salon vocal, avec un panneau de gestion |
| 💤 **Système AFK** | Déplace les membres inactifs en vocal, `/afk` pour y aller soi-même |
| 🎵 **Musique** | SoundCloud, Spotify, YouTube, Apple Music, file d'attente, boucle, volume |
| 🌍 **Traduction** | `/traduire` ou clic droit sur un message |
| 🗣️ **Langue du bot** | Tout le bot en français ou en anglais (noms des commandes compris), au choix avec `/language` ou selon la langue de la communauté |
| 🤖 **Assistant IA** | T'DA répond à tes questions avec sa voix de radio, et peut préparer une sanction (avec confirmation). Réservé aux 18 ans et plus, âge vérifié |
| 🔢 **Compteurs** | Membres, personnes en ligne, boosts, parties créées… ou compteurs personnalisés |
| 🖥️ **Site et dashboard** | [tdabot.fr](https://tdabot.fr) : statut en direct, historique des nouveautés, contact, tchat avec le créateur, ton profil, et dashboard pour régler tous les modules et la boutique, gérer les membres et lancer des animations depuis le navigateur, plus le guide du bot et le guide du staff en PDF |
| 📈 **Statistiques** | Graphiques d'activité, classements, bilan hebdomadaire, statistiques en direct sur le site, fiche de stats de chaque membre sur le dashboard, option pour ne pas être compté |

🔒 **Données personnelles** : avec `/mes-donnees`, chacun peut voir, télécharger ou faire supprimer ses données (RGPD).

## 🚀 Démarrer

1. Clique sur **Ajouter T'DA Bot** ci-dessus et choisis ton serveur.
2. Place le rôle du bot **tout en haut** de la liste des rôles.
3. Tape `/config`, choisis une catégorie et règle les modules que tu veux, ou fais-le depuis le [dashboard](https://tdabot.fr/dashboard).
4. `/aide` affiche toutes les commandes.

Une question ou un bug ? Utilise `/bug` ou `/suggestion` (aussi en MP avec le bot), parle directement au créateur avec `/parler-au-createur` en MP, ou viens sur le [serveur support](https://discord.gg/DMF2hAPzBW).

---

<sub>© T'DA. Tous droits réservés. Le code source de T'DA Bot n'est pas public.</sub>
