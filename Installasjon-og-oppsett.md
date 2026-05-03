# Installasjon og oppsett 🛠️

Her finner du instruksjoner for å sette opp Inebotten lokalt eller på en server.

## Forutsetninger
- Python 3.12 eller nyere
- En Discord-konto (selvbot-bruker)
- (Valgfritt) LM Studio for lokal AI eller OpenRouter-API-nøkkel for skybasert AI.

## Hurtigstart
1.  **Klone repositoriet:**
    ```bash
    git clone https://github.com/Reedtrullz/inebotten-discord.git
    cd inebotten-discord
    ```
2.  **Kjør installasjonsmanuset:**
    ```bash
    python3 setup.py
    ```
    Dette manuset vil:
    - Opprette et virtuelt miljø (.venv)
    - Installere alle nødvendige avhengigheter
    - Hjelpe deg med å konfigurere `.env`-filen med Discord-token og API-nøkler.

## Starte boten
For å starte både AI-broen og selve boten samtidig:
```bash
python3 scripts/run_both.py
```

## Dashboard
Når boten kjører, kan du få tilgang til dashboardet på:
`http://localhost:8080`