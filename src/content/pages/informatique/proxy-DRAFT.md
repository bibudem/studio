---
title: Accéder aux ressources hors campus avec le proxy
description: "Installer l'extension Proxy des bibliothèques UdeM (Chrome, Edge, Firefox) ou configurer le proxy sur Windows, macOS, Android ou Linux pour accéder hors campus aux ressources électroniques : test, dépannage, désinstallation."
aide: info
brouillon: true
derniereMaj: 2026-12-08
---

Le serveur mandataire (proxy) de l'UdeM permet d'accéder aux ressources électroniques des bibliothèques à l'extérieur du campus.


## Installer l'extension {#extension}

L'extension **Proxy des bibliothèques UdeM** configure le proxy pour vous, en quelques clics. Choisissez votre navigateur, cliquez sur **Installer l'extension**, puis suivez la vidéo ou les étapes.

:::::onglets{groupe="navigateur" centre}
:::onglet[Chrome]
::bouton[Installer l'extension pour Chrome]{lien=https://chromewebstore.google.com/detail/proxy-des-biblioth%C3%A8ques-u/imiehadnaphbllbkpkjfmkcadcadmmaf onglet=nouveau type=secondaire alignement=centre logo=/img/navigateurs/chrome.svg}

::video[Vidéo : installer l'extension dans Chrome]{fichier="/videos/proxy-extension-chrome.mp4"}

1. **Ajoutez l'extension** : cliquez sur **Ajouter à Chrome**, puis sur **Ajouter l'extension**.
2. **Épinglez-la** : cliquez sur l'icône en forme de pièce de puzzle, à droite de la barre d'adresse, puis sur la punaise à côté de l'extension. Son icône reste ainsi visible.
3. **Activez le proxy** : ouvrez l'extension et activez l'interrupteur **Utiliser le proxy**.
4. **Testez votre accès** : cliquez sur **Tester mon accès**, puis connectez-vous avec vos identifiants UdeM.

C'est prêt quand le message **Votre configuration Proxy est fonctionnelle** s'affiche.
:::

::::onglet[Firefox]
:::alerte{type="attention" titre="Autorisez les fenêtres privées"}
Pendant l'installation, cochez **Autoriser cette extension à s'exécuter dans des fenêtres privées**. Sans cette autorisation, l'extension ne peut pas activer le proxy.
:::

::bouton[Installer l'extension pour Firefox]{lien=https://addons.mozilla.org/fr/firefox/addon/proxy-des-biblioth%C3%A8ques-udem/ onglet=nouveau type=secondaire alignement=centre logo=/img/navigateurs/firefox.svg}

::video[Vidéo : installer l'extension dans Firefox]{fichier="/videos/proxy-extension-firefox.mp4"}

1. **Ajoutez l'extension** : cliquez sur **Ajouter à Firefox**.
2. **Autorisez les fenêtres privées** : dans la fenêtre qui s'ouvre, cochez **Autoriser cette extension à s'exécuter dans des fenêtres privées**, puis cliquez sur **Ajouter**.
3. **Épinglez-la** : cliquez sur l'icône en forme de pièce de puzzle, à droite de la barre d'adresse, puis sur la roue dentée à côté de l'extension et sur **Épingler à la barre d'outils**.
4. **Activez le proxy** : ouvrez l'extension et activez l'interrupteur **Utiliser le proxy**.
5. **Testez votre accès** : cliquez sur **Tester mon accès**, puis connectez-vous avec vos identifiants UdeM.

C'est prêt quand le message **Votre configuration Proxy est fonctionnelle** s'affiche.
::::

:::onglet[Edge]
Edge installe l'extension depuis le Chrome Web Store : le bouton vous y mène.

::bouton[Installer l'extension pour Edge]{lien=https://chromewebstore.google.com/detail/proxy-des-biblioth%C3%A8ques-u/imiehadnaphbllbkpkjfmkcadcadmmaf onglet=nouveau type=secondaire alignement=centre logo=/img/navigateurs/edge.svg}

::video[Vidéo : installer l'extension dans Edge]{fichier="/videos/proxy-extension-edge.mp4"}

1. **Ajoutez l'extension** : dans la bannière sombre en haut de la page, cliquez sur **Obtenir l'extension** (et non sur **Ajouter à Google Chrome**), puis sur **Ajouter une extension**.
2. **Épinglez-la** : cliquez sur l'icône en forme de pièce de puzzle, à droite de la barre d'adresse, puis sur la punaise à côté de l'extension. Son icône reste ainsi visible.
3. **Activez le proxy** : ouvrez l'extension et activez l'interrupteur **Utiliser le proxy**.
4. **Testez votre accès** : cliquez sur **Tester mon accès**, puis connectez-vous avec vos identifiants UdeM.

C'est prêt quand le message **Votre configuration Proxy est fonctionnelle** s'affiche.
:::
:::::

---

## Autre navigateur ou appareil ? {#autre-navigateur}

Pour Android, Linux, ou si vous ne pouvez pas installer l'extension, utilisez cette méthode alternative.

::::::::accordeon
### Configurer votre système {#selectionner-votre-systeme-d-exploitation}

:::::::onglets{groupe="os-tabs"}
:::::onglet[Windows]
::::onglets{groupe="Windows"}
:::onglet[Windows 11]{valeur="Windows11"}
1. **Démarrer → Paramètres → Réseau et Internet → Proxy** (*ou Mandataire*).
2. Désactivez **Détecter automatiquement les paramètres**.
3. Sous **Utiliser un script d’installation**, cliquez sur **Configurer**.
4. Activez **Utiliser un script de configuration**.
5. Saisissez :copier[https://proxy.umontreal.ca].
6. Cliquez sur **Enregistrer**.

**Tutoriel vidéo**

::video[Tutoriel vidéo : Configurer le serveur mandataire (proxy) (Windows, Windows 11)]{youtube="IApth7W-yzw"}
:::

:::onglet[Windows 10]{valeur="Windows10"}
1. **Démarrer → Paramètres → Réseau et Internet → Proxy**.
2. Activez **Utiliser un script d’installation**.
3. Saisissez :copier[https://proxy.umontreal.ca].
4. Cliquez sur **Enregistrer**.

**Tutoriel vidéo**

::video[Tutoriel vidéo : Configurer le serveur mandataire (proxy) (Windows, Windows 10)]{youtube="dk1oUdLo84Y"}
:::
::::
:::::

::::::onglet[macOS]
:::::onglets{groupe="macOS"}
::::onglet[13 et ultérieurs (récents)]{valeur="13 et ultérieurs"}
:::alerte{type="attention" titre="Attention"}
Apple limite la compatibilité de Safari avec notre proxy. Sur macOS, veuillez utiliser Chrome, Firefox, Edge ou Brave plutôt que Safari.
:::

1. Cliquez sur l'icône Wi‑Fi en haut à droite de l'écran.
2. Cliquez sur **Réglages Wi‑Fi**. Si un cadenas fermé s’affiche, cliquez dessus pour le déverrouiller.
3. Cliquez sur **Détails**.
4. Sélectionnez l'onglet **Serveurs mandataires** → activez **Configuration de serveur mandataire automatique**.
5. Saisissez :copier[https://proxy.umontreal.ca].
6. Cliquez sur **OK**, puis **Appliquer**.

**Tutoriel vidéo**

::video[Tutoriel vidéo : Configurer le serveur mandataire (proxy) (macOS, 13 et ultérieurs (récents))]{youtube="D5VeqdvUNdM"}

:::alerte{type="attention" titre="Attention"}
Cette vidéo montre Safari à titre d'exemple, mais veuillez plutôt utiliser Chrome, Firefox, Edge ou Brave.
:::
::::

::::onglet[macOS 12 et antérieurs (anciens)]{valeur="12 et antérieurs"}
:::alerte{type="attention" titre="Attention"}
Apple limite la compatibilité de Safari avec notre proxy. Sur macOS, veuillez utiliser Chrome, Firefox, Edge ou Brave plutôt que Safari.
:::

1. Cliquez sur l'icône Wi‑Fi en haut à droite de l'écran.
2. Cliquez sur **Préférences réseau**. Si un cadenas fermé s’affiche, cliquez dessus pour le déverrouiller avec le mot de passe administrateur.
3. Cliquez sur **Avancé**.
4. Sélectionnez l'onglet **Proxys** → activez **Configuration de serveur mandataire automatique**.
5. Saisissez :copier[https://proxy.umontreal.ca].
6. Cliquez sur **OK**, puis **Appliquer**.

Pour désinstaller le proxy, refaites les mêmes étapes et désactivez **Configuration de serveur mandataire automatique** à l’étape 4.

**Tutoriel vidéo**

::video[Tutoriel vidéo : Configurer le serveur mandataire (proxy) (macOS, macOS 12 et antérieurs (anciens))]{youtube="Qy5FlukamTM"}

:::alerte{type="attention" titre="Attention"}
Cette vidéo montre Safari à titre d'exemple, mais veuillez plutôt utiliser Chrome, Firefox, Edge ou Brave.
:::
::::
:::::
::::::

::::onglet[iOS et iPadOS]{valeur="iOS"}
:::alerte{type="attention" titre="Attention"}
Apple limite la compatibilité de Safari avec notre proxy. Sur iPhone et iPad, veuillez utiliser le [VPN](/informatique/vpn) plutôt que le proxy.
:::
::::

:::onglet[Android]
1. Glissez le doigt du haut vers le bas (2 fois) et touchez le Wi‑Fi.
2. **Plus de paramètres → Modifier le réseau → Options avancées**.
3. Sous **Serveur mandataire**, sélectionnez **Config. auto du mandataire**.
4. Saisissez :copier[https://proxy.umontreal.ca].
5. Touchez **Enregistrer**.
:::

:::onglet[Linux]
1. Cliquez sur **Wi-Fi** (en haut à droite)
2. Cliquez sur **Paramètres**
3. Cliquez sur **Réseau**
4. Activez **Serveur mandataire** ou **Proxy**
5. Cliquez sur **Automatique**
6. Dans URL de configuration, tapez sans espace :copier[https://proxy.umontreal.ca]
7. Fermez la fenêtre
:::
:::::::

### Tester la configuration du système {#tester-configuration}

1. Ouvrez [testproxy.umontreal.ca](https://testproxy.umontreal.ca).
2. Connectez-vous avec vos identifiants UdeM.
3. Vérifiez que le message **« Votre configuration Proxy est fonctionnelle »** s'affiche.
::::::::



## Dépannage et désinstallation {#aide}

:::::::accordeon
### Dépannage {#depannage}

::::::onglets
:::onglet[Extension]
- Vérifiez que l'interrupteur **Utiliser le proxy** est activé dans l'extension.
- Si vous aviez configuré le proxy dans votre système, [désactivez-le](#desinstaller) pour garder seulement l'extension.
- Firefox : vérifiez que l'extension peut s'exécuter dans les fenêtres privées. Menu → **Extensions et thèmes** → cliquez sur l'extension → à **Exécution dans des fenêtres privées**, choisissez **Autoriser**.
- Refaites le test avec **Tester mon accès**.
:::

:::onglet[Tous les navigateurs]{valeur="Tous navigateurs"}
- [Vérifiez le statut des services TI](https://ti.umontreal.ca/etat-des-services/)
- Désactivez tout **VPN**
- Désactivez tout **bloqueur de publicités**
- Videz la mémoire cache du navigateur et refaites le test (voir l’onglet suivant)
- Testez la configuration dans un autre navigateur
:::

:::onglet[Edge]
- Pour Edge, préfixez le code d’accès par `sim\ab12345`
- Attention au sens de la barre oblique.
- S'il n'est pas possible d'éditer le nom d'utilisateur, cliquez sur l'option **"Utiliser un autre compte"** (ou **"Changer de compte"**). Il peut être nécessaire de défiler la fenêtre d'authentification vers le bas pour voir cette option.
:::

:::onglet[Firefox]
En haut à droite, cliquez sur **Menu ► Options ► Général ► Paramètres ►**, puis cochez **Utiliser les paramètres de Proxy du système**

- Testez la configuration à l'adresse : [testproxy.umontreal.ca](http://testproxy.umontreal.ca)

Si le problème persiste :

- Tapez `about:config` dans la barre d’adresse de Firefox et appuyez sur **Entrée**
- Cliquez sur **Je prends le risque**
- Entrez `ntlm` dans la boîte **Rechercher** et appuyez sur **Entrée**
- Double-cliquez sur `network.automatic-ntlm-auth.allow-proxies` pour changer la valeur à **False**
- Testez la configuration à l'adresse : [testproxy.umontreal.ca](https://testproxy.umontreal.ca)
:::

:::::onglet[Vider le cache]{valeur="ViderCache"}
::::onglets
:::onglet[Chrome]
**PC/Mac :** Menu → supprimer les données de navigation → Période **Depuis le début** → Cochez uniquement **Images et fichiers en cache** → **Supprimer les données**

**ChromeBook :** Menu → supprimer les données de navigation → Période **toutes les données** → Cochez uniquement **Images et fichiers en cache** → **Supprimer les données**

**Android :** Menu → Supp.données de navig.. → Période **Toutes les périodes** → Autres options → cochez uniquement **Images et fichiers mis en cache** → **Supprimer les données**
:::

:::onglet[Firefox]
**PC et Mac** : Menu → Paramètres → **Vie privée et sécurité** → à la section **Cookies et données de sites**, cliquez sur **Effacer les données** → Intervalle à effacer **Tout** → cochez seulement **Fichiers et pages en cache temporaire** → bouton **Effacer**

**Android** : Menu → Paramètres → **Supprimer les données de navigation** → cochez seulement **Images et fichiers mis en cache** → Supprimer les données de navigation → Supprimer
:::

:::onglet[Edge]
**PC/Mac :** Menu → **Supprimer les données de navigation** → Intervalle de temps **À tout moment** → Cochez uniquement **Images et fichiers mis en cache**  → **Effacer maintenant**

**Android :** Menu → Paramètres → Confidentialité et sécurité → Effacer données de navigation → Intervalle **À tout moment** → cochez uniquement **Images et fichiers en cache** → **Supprimer les données**
:::

:::onglet[Safari]
**MAC** : Menu Safari → Réglages (ou Préférences) → Avancées → cochez **Afficher les fonctionnalités de développement web** → menu Développement (en haut) → **Vider les caches** → **Redémarrez l’ordinateur**.

**iOS et iPadOS** (iPhone, iPad, iPod) : Réglages → Apps → Safari → **Effacer l’historique de navigation** → **Tout l'historique** → **Effacer l'historique** →  **Redémarrez l’appareil**.
:::
::::
:::::
::::::

Testez la configuration à : [testproxy.umontreal.ca](https://testproxy.umontreal.ca).

### Désinstaller {#desinstaller}

#### Extension

::::onglets{groupe="navigateur"}
:::onglet[Chrome]
Clic droit sur l'icône de l'extension → **Retirer de Chrome** → **Retirer**.
:::

:::onglet[Firefox]
Clic droit sur l'icône de l'extension → **Supprimer l'extension** → **Supprimer**.
:::

:::onglet[Edge]
Clic droit sur l'icône de l'extension → **Supprimer de Microsoft Edge** → **Supprimer**.
:::
::::

#### Configuration du système

::::::onglets{groupe="os-tabs"}
:::::onglet[Windows]
::::onglets{groupe="Windows"}
:::onglet[Windows 11]{valeur="Windows11"}
1. **Démarrer → Paramètres → Réseau et Internet → Proxy** (*ou Mandataire*).
2. Sous **Utiliser un script d’installation**, cliquez sur **Configurer**.
3. Désactivez **Utiliser un script de configuration**.
4. Cliquez sur **Enregistrer**
5. [Videz la mémoire cache de votre navigateur](#depannage).
6. **Redémarrez l'ordinateur**.
:::

:::onglet[Windows 10]{valeur="Windows10"}
1. **Démarrer → Paramètres → Réseau et Internet → Proxy**.
2. Désactivez **Utiliser un script de configuration**.
3. Cliquez sur **Enregistrer**
4. [Videz la mémoire cache de votre navigateur](#depannage).
5. **Redémarrez l'ordinateur**.
:::
::::
:::::

:::::onglet[macOS]
::::onglets{groupe="macOS"}
:::onglet[13 et ultérieurs (récents)]{valeur="13 et ultérieurs"}
1. Cliquez sur l'icône Wi‑Fi en haut à droite de l'écran.
2. Cliquez sur **Réglages Wi‑Fi**. Si un cadenas fermé s’affiche, cliquez dessus pour le déverrouiller.
3. Cliquez sur **Détails**.
4. Sélectionnez l'onglet **Serveurs mandataires** → Désactivez **Configuration de serveur mandataire automatique**.
5. Cliquez sur **Ok**.
6. [Videz la mémoire cache de votre navigateur](#depannage).
7. **Redémarrez l'ordinateur**.
:::

:::onglet[macOS 12 et antérieurs (anciens)]{valeur="12 et antérieurs"}
1. Cliquez sur l'icône Wi‑Fi en haut à droite de l'écran.
2. Cliquez sur **Préférences réseau**. Si un cadenas fermé s’affiche, cliquez dessus pour le déverrouiller avec le mot de passe administrateur.
3. Cliquez sur **Avancé**.
4. Sélectionnez l'onglet **Proxys** → Désactivez **Configuration de serveur mandataire automatique**.
5. Cliquez sur **Ok**.
6. [Videz la mémoire cache de votre navigateur](#depannage).
7. **Redémarrez l'appareil**.
:::
::::
:::::

:::onglet[iOS et iPadOS]{valeur="iOS"}
1. **Réglages → Wi‑Fi → ⓘ** à côté du réseau sans‑fil.
2. Sous **Serveur mandataire HTTP**, sélectionnez **Non**.
3. Cliquez sur **Enregistrer**
4. [Videz la mémoire cache de votre navigateur](#depannage).
5. **Redémarrez l'appareil**.
:::

:::onglet[Android]
1. Glissez le doigt du haut vers le bas (2 fois) et touchez le Wi‑Fi.
2. **Plus de paramètres → Modifier le réseau → Options avancées**.
3. Sous **Serveur mandataire**, sélectionnez **Aucun**.
4. Touchez **Enregistrer**.
5. [Videz la mémoire cache de votre navigateur](#depannage).
6. **Redémarrez l'appareil**.
:::

:::onglet[Linux]
1. Cliquez sur **Wi-Fi** (en haut à droite)
2. Cliquez sur **Paramètres**
3. Cliquez sur **Réseau**
4. Activez **Serveur mandataire** ou **Proxy**
5. Cliquez sur **Désactiver**, puis fermez la fenêtre.
6. [Videz la mémoire cache de votre navigateur](#depannage).
7. **Redémarrez l'appareil**.
:::
::::::
:::::::
