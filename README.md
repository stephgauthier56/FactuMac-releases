# FactuMac

Application macOS de facturation pour les micro-entreprises en franchise de TVA : prestations libérales (BNC), prestations commerciales ou artisanales (BIC), vente de marchandises, ou plusieurs activités à la fois. Vos données restent sur votre Mac, sauf celles transmises à Stripe ou à Super PDP si vous les activez.

**[Télécharger la dernière version](https://github.com/stephgauthier56/FactuMac-releases/releases/latest)** (DMG et notice) · macOS 15 ou plus récent, Apple Silicon ou Intel

L'application n'est pas encore signée par un certificat Apple Developer ID : macOS bloque la première ouverture. La notice explique comment l'autoriser.

## Ce que fait FactuMac

- **Devis et factures** : clients retrouvés par SIRET, acomptes, soldes, avoirs et débours, avec votre logo et vos couleurs.
- **Factures récurrentes** : le brouillon d'un forfait mensuel ou d'un hébergement annuel est préparé à la bonne date. Vous le vérifiez, puis vous l'émettez.
- **Encaissements** : import d'un relevé bancaire (OFX ou CSV), relances suivies, livre de recettes.
- **Achats** : registre des achats avec justificatifs, refacturation au client.
- **URSSAF et seuils** : chiffre d'affaires à déclarer et cotisations estimées pour chaque activité, alertes sur la franchise de TVA et le plafond micro.
- **Facture électronique** : PDF Factur-X à l'émission et, en option, envoi automatique à la plateforme agréée Super PDP, suivi des statuts et réception des factures fournisseurs.
- **Paiement par carte**, en option : lien et QR code Stripe sur les factures, paiements pointés automatiquement.
- **Dossier comptable** annuel, sauvegarde automatique quotidienne et plusieurs bases.

Stripe et Super PDP demandent chacun un compte et facturent leurs propres frais. Tout le reste fonctionne sans eux.

### Limites actuelles

- Le passage à la TVA n'est pas géré.
- Les ventes aux particuliers et aux clients étrangers ne sont pas encore transmises à la plateforme agréée (e-reporting).
- L'ACRE, la Cipav et les meublés de tourisme ont d'autres taux, à saisir à la main.

Le détail de chaque version est dans les [notes de version](https://github.com/stephgauthier56/FactuMac-releases/releases).

## Captures d'écran

Toutes les données affichées sont fictives.

### Accueil
![Accueil : recettes, seuils, prochaine déclaration URSSAF et factures à encaisser](captures/1-accueil.png)

### Facture et son PDF Factur-X
![Facture de solde avec acompte déduit et débours](captures/2-facture.png)

### Factures récurrentes
![Factures récurrentes : client, rythme, prochaine date et montant](captures/5-factures-recurrentes.png)

### Import d'un relevé bancaire
![Import d'un relevé : virements reçus et factures proposées, à valider](captures/6-releve-bancaire.png)

### Livre de recettes
![Livre de recettes de l'année avec totaux par mois](captures/3-livre-de-recettes.png)

### Déclaration URSSAF
![Déclaration URSSAF mois par mois avec cotisations estimées](captures/4-urssaf.png)

## À propos de ce dépôt

Ce dépôt public ne contient que les versions publiées de FactuMac (DMG et notice, dans les Releases), les captures ci-dessus et le fichier `appcast.xml` lu par la mise à jour automatique de l'application. Le code source est privé.
