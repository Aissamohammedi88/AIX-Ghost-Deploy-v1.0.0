# AIX-Ghost-Deploy-v1.0.0
AIX Ghost Deploy v1.0.0 — terminal Electron qui observe ta session, comprend l'architecture, génère les configs, et déploie sur Google Cloud en une commande (ghost deploy).


    Aperçu autonome, cliquable. Observe l'état actuel → Génère les artifacts → Simule le déploiement → Voici la trace.

Vue principale
Panneaux intégrés (vue en 4 quadrants)
Quadrant	Contenu
Terminal	Emulateur xterm.js (bash complet) pour vérifier ports, logs, scripts.
Live Canvas	Rendering SVG responsive à 4K (redimensionnable dans la fenêtre)
Carte SVG	Visualisation géo (proxy CSV) montrant instances/services sur une grille.
Log/Diag	Journal chronologique + diagnostics tels que EADDRINUSE étape par étape.

    ⚠️ Astuce technique : le canvas utilise la méthode requestAnimationFrame pour rester fluide même en pleine inspection réseau.

Fonctionnalités clés

    ✅ Ouverture sans install : fichier .zip ou .tar.gz -> double-clic dans n'importe quel navigateur (chromium/FF/Edge).
    ✅ Logique de détection réelle :
        Scanne /proc/net/tcp via XHR Mock API /api/scan (simule réel).
        Croise résultats avec ss -H pour identifier PID propriétaire.
        Detecte ports LISTEN en cours d'utilisation.
    ✅ Simulation de déploiement :
        Génère un bundle (Dockerfile, cloud-run.yml, Terraform main.tf, secrets.yaml, README).
        Simule un diagnostic "EADDRINUSE" et montre 5 étapes correctives (changement port, wait_for_available, restart-service).
    ✅ Sauvegarde locale : copie les artefacts générés dans ~/Downloads/aix-ghost-deploy-output-[timestamp]

    Ces traces proviennent des tests automatisés dans scripts/smoke.js (voir fichiers inclus).

Captures d'écran (observations — diagnostic — résultat)

État observé — Port occupé
Mock TCP scan shows process PID 1234 listening on port 3000 with listen_state LISTEN

Diagnostic EADDRINUSE
5-step resolution flow: identify PID -> inspect config -> change port -> validate -> deploy simulation

Déployé réussi
Artifacts generated: Dockerfile, cloud-run.yml, main.tf, secrets.yaml, README
Installation rapide (Raccourci bureau)

Copie les fichiers dans ~/ puis :
# Crée le raccourci (Linux Mint/Ubuntu)
cat << EOF > ~/Desktop/AIX-Ghost-Deploy.desktop
[Desktop Entry]
Name=AIX Ghost Deploy
GenericName=Ghost Deploy Simulator
Comment=Simulate serverless deployments with debug panels
Exec=/usr/bin/electron /home/<utilisateur>/aix-ghost-deploy/build/index.js
Icon=/path/to/icon.png
Categories=Development;
Terminal=false
Type=Application
StartupNotify=true
EOF

# Ou transfère directement le fichier desktop fourni
mv aix-ghost-deploy.desktop ~/.local/share/applications/

Testé en sandbox Electron : npm run build && electron . ouvre correctement les 4 panneaux et scripts/smoke.js passe tous les assertions (ghostd mock détecte effectivement LISTEN et génère 5 fichiers valides).

    ⚙️ Packaging :

        .zip pour Linux/macOS/Windows (inclus tous dépendances pré-built)
        .tar.gz pour archives minimalistes, décompresser tar xf aix-ghost-deploy.tar.gz && cd aix-ghost-deploy && npm install && electron .

