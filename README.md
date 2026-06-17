# Tests Cypress — ELC Books (staging.elcbooks.com)

## Installation

```bash
npm install
npx cypress install
```

## Lancer les tests

```bash
# Tous les tests (headless)
npm test

# Avec navigateur visible
npm run test:headed

# Mode interactif / Test Runner (recommande pour la mise au point)
npm run test:ui

# Sur un navigateur spécifique
npm run test:chrome
```

## Avant de lancer le test d'achat complet

1. **Creer un compte** sur https://staging.elcbooks.com/client/compte
2. **Mettre a jour** `cypress/fixtures/testData.ts` avec vos identifiants
3. **Inspecter le tunnel de paiement** directement dans le Test Runner :

```bash
npm run test:ui
```

Naviguez jusqu'a la page de confirmation de commande. Playwright
enregistre tous les selecteurs dans une fenetre separee — copiez-les
dans `pages/CheckoutPage.ts` pour completer les etapes 10-15.

## Structure

```
cypress/
  e2e/
    purchase-book.cy.ts    <- tests E2E
  fixtures/
    testData.ts            <- données de test
  support/
    commands.ts            <- commandes Cypress personnalisées
    e2e.ts                 <- configuration globale (hooks, imports)
pages/
  BasePage.ts              <- utilitaires communs
  HomePage.ts              <- accueil + navigation
  CataloguePage.ts         <- liste des livres
  ProductPage.ts           <- fiche livre
  CartPage.ts              <- panier
  LoginPage.ts             <- connexion
  CheckoutPage.ts          <- tunnel de paiement (étapes 10-15)
cypress.config.ts          <- configuration Cypress (baseUrl, etc.)
```

## Pourquoi pas de barre de recherche ?

Le site ELC n'expose pas de moteur de recherche textuel dans sa navigation.
Les livres sont accessibles par URL slug (`/client/[slug-du-livre]`) ou
par theme catalogue. Le test navigue donc directement par URL avec (`cy.visit()`), ce qui est
plus rapide et plus stable qu'une recherche textuelle.
