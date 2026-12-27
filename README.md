# Awesome Immobilier France 🇫🇷

[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

> Liste de ressources gratuites pour l'immobilier et la construction en France — outils, simulateurs, données ouvertes, API, guides, réglementation.

Contributions bienvenues ! Voir [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Sommaire

- [Simulateurs et calculateurs](#simulateurs-et-calculateurs)
- [Données ouvertes](#données-ouvertes)
- [API et services](#api-et-services)
- [Cartographie et SIG](#cartographie-et-sig)
- [Guides et références](#guides-et-références)
- [Normes et réglementation](#normes-et-réglementation)
- [Labels et certifications](#labels-et-certifications)
- [Financement et aides](#financement-et-aides)
- [Annonces et portails](#annonces-et-portails)
- [Diagnostics immobiliers](#diagnostics-immobiliers)
- [Logiciels et outils pro](#logiciels-et-outils-pro)
- [Communautés](#communautés)
- [Chaînes YouTube et podcasts](#chaînes-youtube-et-podcasts)
- [Projets GitHub liés](#projets-github-liés)

---

## Simulateurs et calculateurs

| Outil | Description | Gratuit |
|-------|-------------|---------|
| [Simulateur Prix Construction Maison](https://simulateur-prix-construction-maison.fr/) | Estimation du coût de construction d'une maison neuve en France — 36 critères, 25 postes budgétaires, résultat par email | ✅ |
| [Calculette ForumConstruire](https://www.forumconstruire.com/calculatrices/) | Ensemble de calculatrices pour la construction (PTZ, surface, matériaux) | ✅ |
| [Simulateur PTZ - ANIL](https://www.anil.org/outils/outils-de-calcul/votre-pret-a-taux-zero/) | Simulateur officiel du Prêt à Taux Zéro | ✅ |
| [Simulateur frais de notaire](https://www.immobilier.notaires.fr/fr/frais-de-notaire) | Calcul des frais de notaire (Chambre des Notaires) | ✅ |
| [Budget-Maison.com](https://budget-maison.com/) | Estimation rapide du budget construction | ✅ |
| [Simulateur MaPrimeRénov'](https://france-renov.gouv.fr/aides/simulation) | Simulation des aides à la rénovation énergétique (France Rénov') | ✅ |
| [Simulateur DPE](https://www.dpe.info/) | Estimation du diagnostic de performance énergétique | ✅ |
| [Calcul taxe d'aménagement](https://www.cohesion-territoires.gouv.fr/taxe-damenagement) | Simulateur officiel de la taxe d'aménagement | ✅ |
| [Simulateur capacité d'emprunt - Meilleurtaux](https://www.meilleurtaux.com/credit-immobilier/simulation-de-pret-immobilier/calcul-de-mensualites.html) | Calculateur de mensualités et capacité d'emprunt | ✅ |
| [Simulateur Pretto](https://www.pretto.fr/simulation-pret-immobilier/) | Simulation prêt immobilier avec offres de banques partenaires | ✅ |
| [Simulateur CAFPI](https://www.cafpi.fr/votre-projet/calculer-mon-pret-immobilier) | Calcul de capacité d'emprunt et offres de prêt | ✅ |
| [Simulateur plus-value immobilière](https://www.service-public.fr/simulateur/calcul/plus-value-immobiliere) | Calcul officiel de la plus-value à la revente | ✅ |
| [Simulateur Pinel / Denormandie](https://www.impots.gouv.fr/particulier/les-reductions-et-credits-dimpots-au-titre-de-linvestissement-immobilier) | Dispositifs de défiscalisation immobilière | ✅ |
| [Simulateur taxe foncière](https://www.impots.gouv.fr/particulier/calcul-de-la-taxe-fonciere) | Estimation de la taxe foncière annuelle | ✅ |
| [energie-batiment-fr](https://github.com/joseph262626/energie-batiment-fr) | Bibliothèque Python et serveur MCP : décret tertiaire, décret BACS, déstratification CEE (BAT-TH-142), DPE locatif, échéances réglementaires | ✅ |

## Données ouvertes

| Ressource | Description | Format |
|-----------|-------------|--------|
| [DVF - Demandes de Valeurs Foncières](https://app.dvf.etalab.gouv.fr/) | Toutes les transactions immobilières en France (Etalab/DGFiP) | CSV, API |
| [DVF+ Cerema](https://datafoncier.cerema.fr/dvf) | Version enrichie de DVF par le Cerema | CSV |
| [Base Adresse Nationale](https://adresse.data.gouv.fr/) | Adresses géolocalisées de toute la France | CSV, API |
| [Cadastre - data.gouv.fr](https://cadastre.data.gouv.fr/) | Données cadastrales ouvertes | GeoJSON, SHP |
| [Données INSEE Logement](https://www.insee.fr/fr/statistiques?theme=48) | Statistiques sur le logement et la construction | XLS, CSV |
| [Sitadel2](https://www.statistiques.developpement-durable.gouv.fr/liste-des-jeux-de-donnees-de-la-base-sitadel2) | Base de données des permis de construire (SDES) | CSV |
| [Prix des terrains à bâtir - EPTB](https://www.statistiques.developpement-durable.gouv.fr/prix-des-terrains-a-batir) | Enquête annuelle sur le prix des terrains (SDES) | XLS |
| [Indice BT01](https://www.insee.fr/fr/statistiques/serie/001711499) | Indice national du coût de la construction (INSEE) | CSV |
| [Base BIEN / Perval](https://www.notaires.fr/fr/immobilier-fiscalite/prix-et-tendances-de-limmobilier/les-bases-immobilieres-des-notaires) | Bases de données immobilières des notaires | Accès restreint |
| [Fichiers fonciers (Cerema)](https://datafoncier.cerema.fr/donnees/fichiers-fonciers) | Données fiscales enrichies sur le foncier (MAJIC) | CSV |
| [Base DPE - ADEME](https://data.ademe.fr/datasets/dpe-v2-logements-existants) | Base complète des diagnostics de performance énergétique | CSV, API |
| [RPG - Registre Parcellaire Graphique](https://www.data.gouv.fr/fr/datasets/registre-parcellaire-graphique-rpg/) | Parcellaire agricole (utile pour terrains) | GeoJSON |
| [Plan cadastral informatisé (PCI)](https://cadastre.data.gouv.fr/datasets/plan-cadastral-informatise) | Parcelles, sections, bâtiments | GeoJSON, DXF |
| [Géorisques](https://www.georisques.gouv.fr/) | Risques naturels et technologiques par parcelle | API, carte |
| [Indice BEE du coût du chauffage (mensuel)](https://www.data.gouv.fr/datasets/indice-bee-du-cout-du-chauffage-mensuel) | Indice mensuel du coût du chauffage par énergie (pompe à chaleur, gaz, fioul, granulés, électricité), Licence Ouverte 2.0 | CSV |

## API et services

| Service | Description | Accès |
|---------|-------------|-------|
| [API DVF](https://api.cquest.org/dvf) | API REST pour interroger les données DVF | Gratuit |
| [API Adresse](https://api-adresse.data.gouv.fr/) | Géocodage et recherche d'adresses | Gratuit |
| [API Géo](https://geo.api.gouv.fr/) | Communes, départements, régions | Gratuit |
| [API Cadastre](https://api.gouv.fr/les-api/api-carto-cadastre) | Parcelles cadastrales | Gratuit |
| [API DPE - ADEME](https://data.ademe.fr/datasets/dpe-v2-logements-existants) | Accès aux données DPE via API | Gratuit |
| [API Géorisques](https://api.gouv.fr/les-api/api-georisques) | Interrogation des risques naturels et technologiques | Gratuit |
| [API Carto - Urbanisme](https://api.gouv.fr/les-api/api-carto-gpu) | Zonage PLU, servitudes d'utilité publique | Gratuit |
| [API BAN (Base Adresse Nationale)](https://api-adresse.data.gouv.fr/search/) | Autocomplétion, géocodage, reverse geocoding | Gratuit |
| [API France Rénov'](https://france-renov.gouv.fr/) | Aides à la rénovation énergétique | Gratuit |
| [API ENEDIS Open Data](https://data.enedis.fr/) | Données de consommation électrique anonymisées | Gratuit |
| [API GRDF Open Data](https://opendata.grdf.fr/) | Données de consommation gaz | Gratuit |
| [API SIRENE](https://api.insee.fr/catalogue/site/themes/wso2/subthemes/insee/pages/item-info.jag?name=Sirene&version=V3.11) | Identification des entreprises (constructeurs, artisans) | Gratuit |

## Cartographie et SIG

| Outil | Description |
|-------|-------------|
| [Géoportail](https://www.geoportail.gouv.fr/) | Cartes et photos aériennes IGN — cadastre, relief, zones inondables |
| [Géoportail de l'Urbanisme](https://www.geoportail-urbanisme.gouv.fr/) | PLU, POS, cartes communales, servitudes |
| [Cadastre.gouv.fr](https://www.cadastre.gouv.fr/) | Consultation officielle du cadastre |
| [Remonter le temps (IGN)](https://remonterletemps.ign.fr/) | Photos aériennes historiques — vérifier l'évolution d'un terrain |
| [Géorisques](https://www.georisques.gouv.fr/) | Cartographie des risques naturels et technologiques |
| [InfoTerre (BRGM)](https://infoterre.brgm.fr/) | Géologie, hydrogéologie, cavités souterraines |
| [PPRI Viewer](https://www.georisques.gouv.fr/risques/inondations/donnees) | Plans de prévention des risques d'inondation |

## Guides et références

| Guide | Source | Sujet |
|-------|--------|-------|
| [Prix construction maison 2026](https://simulateur-prix-construction-maison.fr/prix-construction-maison/) | Simulateur Construction | Guide complet des tarifs au m² et budget |
| [Guide ANIL - Faire construire](https://www.anil.org/votre-projet/vous-achetez-vous-construisez/vous-faites-construire/) | ANIL | Démarches pour faire construire |
| [RE2020 - Explications](https://www.ecologie.gouv.fr/politiques-publiques/reglementation-environnementale-re2020) | Ministère | Réglementation environnementale |
| [CCMI - Service Public](https://www.service-public.fr/particuliers/vosdroits/F2981) | Service-Public.fr | Contrat de construction de maison individuelle |
| [Assurance Dommages-Ouvrage](https://www.service-public.fr/particuliers/vosdroits/F2032) | Service-Public.fr | Assurance obligatoire construction |
| [Permis de construire](https://www.service-public.fr/particuliers/vosdroits/F1986) | Service-Public.fr | Démarches et formulaires Cerfa |
| [Guide étude de sol G2](https://www.qualite-logement.org/) | Qualité Construction | Obligations depuis la loi ELAN |
| [Garanties constructeur](https://www.service-public.fr/particuliers/vosdroits/F2958) | Service-Public.fr | Garantie décennale, biennale, parfait achèvement |
| [Véranda, extension, surélévation](https://www.service-public.fr/particuliers/vosdroits/F17578) | Service-Public.fr | Autorisations d'urbanisme pour agrandissement |
| [Glossaire de la construction](https://simulateur-prix-construction-maison.fr/glossaire-construction-maison/) | Simulateur Construction | Définitions des termes techniques (CCMI, VRD, RE2020, G2…) |
| [Coûts cachés d'une construction](https://simulateur-prix-construction-maison.fr/couts-caches-construction/) | Simulateur Construction | Frais annexes : notaire, viabilisation, taxes, dommages-ouvrage |
| [Calcul des frais de notaire](https://www.notaires.fr/fr/immobilier-fiscalit%C3%A9/fiscalit%C3%A9-et-gestion-du-patrimoine/les-frais-dacquisition-dits-frais-de-notaire) | Notaires de France | Barème officiel des frais d'acquisition |

## Normes et réglementation
- **RE2020** — Réglementation Environnementale 2020, obligatoire depuis janvier 2022 pour les maisons individuelles
- **NF DTU** — Normes de mise en œuvre des ouvrages de bâtiment ([liste AFNOR](https://www.boutique.afnor.org/))
- **Eurocodes** — Normes européennes de calcul des structures
- **PLU** — Plan Local d'Urbanisme, consultable en mairie ou sur [Géoportail de l'Urbanisme](https://www.geoportail-urbanisme.gouv.fr/)
- **Loi ELAN (2018)** — Évolution du Logement, de l'Aménagement et du Numérique — étude de sol G2 obligatoire en zone argileuse
- **Loi Climat et Résilience (2021)** — Interdiction progressive de location des passoires thermiques (DPE F et G)
- **Audit énergétique obligatoire** — Depuis avril 2023 pour la vente de logements classés F ou G
- **ZAN (Zéro Artificialisation Nette)** — Objectif de réduction de moitié de la consommation foncière d'ici 2031
- **CSTB** — [Centre Scientifique et Technique du Bâtiment](https://www.cstb.fr/), évaluations techniques et certifications
- **AQC** — [Agence Qualité Construction](https://qualiteconstruction.com/), prévention des désordres dans le bâtiment

## Labels et certifications

| Label / Certification | Description |
|---|---|
| [Qualibat](https://www.qualibat.com/) | Qualifications professionnelles des entreprises du bâtiment |
| [RGE (Reconnu Garant de l'Environnement)](https://www.faire.gouv.fr/trouver-un-professionnel) | Label requis pour bénéficier des aides à la rénovation énergétique |
| [NF Habitat / NF Habitat HQE](https://www.cerqual.fr/) | Certification qualité logement (Cerqual) |
| [Effinergie](https://www.effinergie.org/) | Labels haute performance énergétique (BBC, BEPOS) |
| [BiodiverCity](https://www.biodivercity.fr/) | Label biodiversité pour les bâtiments |
| [BREEAM France](https://www.breeam.fr/) | Certification environnementale internationale |
| [HQE Bâtiment Durable](https://www.hqegbc.org/) | Démarche Haute Qualité Environnementale |
| [Acermi](https://www.acermi.com/) | Certification des isolants thermiques |
| [Maison Passive France](https://www.lamaisonpassive.fr/) | Label Passivhaus |

## Financement et aides

| Aide / Dispositif | Description |
|---|---|
| [Prêt à Taux Zéro (PTZ)](https://www.anil.org/outils/outils-de-calcul/votre-pret-a-taux-zero/) | Prêt sans intérêt pour primo-accédants (neuf et ancien avec travaux) |
| [MaPrimeRénov'](https://france-renov.gouv.fr/) | Aide à la rénovation énergétique (montant selon revenus et travaux) |
| [Éco-PTZ](https://www.service-public.fr/particuliers/vosdroits/F19905) | Prêt à taux zéro pour travaux de rénovation énergétique |
| [Prêt Action Logement](https://www.actionlogement.fr/) | Prêt employeur à taux réduit (1 %) pour salariés du privé |
| [TVA réduite 5,5 %](https://www.service-public.fr/particuliers/vosdroits/F35006) | TVA réduite pour travaux d'amélioration énergétique |
| [Aides des collectivités locales](https://www.anil.org/outils/outils-de-calcul/les-aides-locales-a-laccession/) | Subventions régionales, départementales et communales |
| [CEE (Certificats d'Économies d'Énergie)](https://www.ecologie.gouv.fr/politiques-publiques/certificats-economies-denergie) | Primes énergie versées par les fournisseurs |

## Annonces et portails

| Portail | Spécialité |
|---------|-----------|
| [SeLoger](https://www.seloger.com/) | Annonces immobilières achat/location/neuf |
| [LeBonCoin Immobilier](https://www.leboncoin.fr/immobilier/) | Particuliers et pros, achat et location |
| [PAP.fr](https://www.pap.fr/) | De particulier à particulier |
| [Bien'ici](https://www.bienici.com/) | Moteur de recherche immobilier avec carte 3D |
| [Logic-Immo](https://www.logic-immo.com/) | Annonces neuf et ancien |
| [Superimmo](https://www.superimmo.com/) | Agrégateur d'annonces immobilières |
| [Propriétés Le Figaro](https://proprietes.lefigaro.fr/) | Immobilier de prestige |
| [Terrain-Construction.com](https://www.terrain-construction.com/) | Terrains à bâtir et constructeurs |

## Diagnostics immobiliers

| Diagnostic | Obligatoire | Détails |
|------------|------------|---------|
| DPE (Performance Énergétique) | Vente et location | Classement A à G, valable 10 ans |
| Amiante | Vente (avant 1997) | Repérage matériaux amiantés |
| Plomb (CREP) | Vente et location (avant 1949) | Constat de risque d'exposition au plomb |
| Termites | Vente (zones déclarées) | Valable 6 mois |
| Gaz | Vente et location (installation > 15 ans) | Valable 3 à 6 ans |
| Électricité | Vente et location (installation > 15 ans) | Valable 3 à 6 ans |
| ERP (État des Risques) | Vente et location | Risques naturels, technologiques, sismiques |
| Assainissement | Vente | Conformité installation non collective |
| Audit énergétique | Vente (F et G) | Obligatoire depuis avril 2023 |

## Logiciels et outils pro

| Outil | Description | Public |
|-------|-------------|--------|
| [RT-RE Bâtiment](https://www.rt-batiment.fr/) | Moteur de calcul réglementaire RE2020 | Bureaux d'études |
| [CYPE](https://www.cype.fr/) | Suite de calcul structure, thermique, acoustique | Ingénieurs BTP |
| [Archicad](https://graphisoft.com/fr/archicad) | Logiciel BIM pour architectes | Architectes |
| [Revit](https://www.autodesk.fr/products/revit/overview) | Modélisation BIM (Autodesk) | Architectes, BET |
| [Sweet Home 3D](https://www.sweethome3d.com/fr/) | Aménagement intérieur 3D gratuit | Particuliers |
| [Kozikaza](https://www.kozikaza.com/) | Plan 3D maison en ligne gratuit | Particuliers |
| [SketchUp](https://www.sketchup.com/fr) | Modélisation 3D accessible | Tous publics |
| [HomeByMe](https://home.by.me/fr/) | Plan 3D maison gratuit (3DS) | Particuliers |
| [Cedreo](https://cedreo.com/fr/) | Logiciel de plan 3D pour constructeurs | Pros |
| [Polantis](https://www.polantis.com/) | Bibliothèque 3D de produits du bâtiment (BIM) | Architectes, BET |

## Communautés

| Communauté | Type | Membres |
|------------|------|---------|
| [ForumConstruire](https://www.forumconstruire.com/) | Forum | 434 000+ |
| [r/immobilier](https://www.reddit.com/r/immobilier/) | Reddit | Actif |
| [r/vosfinances](https://www.reddit.com/r/vosfinances/) | Reddit | Actif |
| [BricoZone](https://www.bricozone.fr/) | Forum | Franco-belge |
| [Maisons et Bois](https://www.maisons-et-bois.com/discussions/) | Forum | Construction bois |
| [LesConstructeurs.fr](https://www.forumconstruire.com/recits/) | Récits | Journaux de construction |

## Chaînes YouTube et podcasts

| Chaîne / Podcast | Sujet |
|---|---|
| [Passion Rénovation](https://www.youtube.com/@PassionRenovation) | Rénovation et auto-construction |
| [Bricolage avec Robert](https://www.youtube.com/@BricolageAvecRobert) | Travaux pratiques maison |
| [L'immobilier par SeLoger](https://www.youtube.com/@SeLoger) | Marché immobilier, conseils achat |
| [MyDécisif](https://www.youtube.com/@mydecisif) | Maîtrise d'ouvrage, construction maison |

## Projets GitHub liés

| Projet | Description |
|---|---|
| [dvf-api](https://github.com/cquest/dvf_as_api) | API open-source pour les données DVF |
| [ban-geocoder](https://github.com/BaseAdresseNationale) | Outils de géocodage BAN |
| [cadastre-mvt](https://github.com/etalab/cadastre) | Tuiles vectorielles du cadastre |
| [DPE open data scripts](https://github.com/MTES-MCT) | Scripts de traitement données DPE |

---

## Contribuer

Voir [CONTRIBUTING.md](CONTRIBUTING.md) pour les instructions.

## Licence

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
