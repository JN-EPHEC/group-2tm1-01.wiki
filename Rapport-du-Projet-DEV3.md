PROJET_DEV3_KINE/ (Dépôt GitHub)
├── .github/workflows/cd-frontend.yml   ───► [ GitHub Actions ] (Déclenche le Pipeline)
├── client/ (Code Source Frontend)      ───► [ Build Automatique ] ──► Compile le dossier dist/
├── server/ (Code Source API Backend)   ───► [ Docker Compose ]   ──► Build l'image de l'API
└── vps/                                ───► Contexte de configuration du serveur d'hébergement