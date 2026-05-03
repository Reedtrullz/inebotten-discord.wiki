# Sikkerhet og Personvern 🛡️

Sikkerhet er en prioritet i Inebotten-prosjektet. Vi jobber kontinuerlig med å sikre at boten er trygg å bruke og at personopplysninger beskyttes.

## Tiltak
- **Intent Hardening:** Vi bruker robuste regulære uttrykk med helords-matching (\b) for å unngå at boten trigger på feil grunnlag (false positives).
- **Maskering av data:** Sensitiv informasjon som API-nøkler og interne ID-er maskeres eller fjernes fra logger.
- **Sikre rettigheter:** Konfigurasjonsfiler (.env) opprettes med begrensede rettigheter (0600).
- **Least Privilege:** GitHub Actions-workflows kjører med minimale rettigheter (permissions: contents: read).

## Personvern
- Boten lagrer kun nødvendig data for å fungere, som f.eks. påminnelser og kalenderhendelser.
- Dialoghistorikk brukes kun for å gi AI-en kontekst i den pågående samtalen.