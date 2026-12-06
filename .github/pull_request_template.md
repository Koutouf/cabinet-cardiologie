Description
<!-- Que fait cette PR ? 2 à 3 phrases. Pourquoi ce changement ? -->
Module concerné
[ ] Binôme A : domaine Réservation (User, Medecin, Indisponibilite, RendezVous)
[ ] Binôme B : domaine Médical (DossierMedical, Medicament, Ordonnance, LigneOrdonnance)
[ ] Commun (configuration, layout, documentation)
Type de changement
[ ] Nouvelle fonctionnalité (`feat`)
[ ] Correction de bug (`fix`)
[ ] Documentation (`docs`)
[ ] Configuration / maintenance (`chore`)
[ ] Tests (`test`)
Ce qui a été fait
<!-- Liste courte : entités, formulaires, contrôleurs, templates, services... -->


Captures d'écran (si changement visible)
<!-- Glissez les images ici -->
Vérifications du développeur
[ ] L'application démarre et les pages concernées fonctionnent (`symfony serve`)
[ ] `git pull origin develop` fait avant de créer la migration
[ ] Une seule migration ajoutée si le schéma change, et `doctrine:schema:validate` est OK
[ ] Les fixtures se chargent sans erreur si elles ont été modifiées
[ ] Aucun fichier sensible commité (`.env.local`, clés `*.pem` / `*.key`, `public/uploads/`, `vendor/`, `var/`)
[ ] Aucune classe de l'autre binôme modifiée sans accord (par exemple `User`)
[ ] Les messages de commit respectent le format `feat:`, `fix:`, `docs:`, `chore:`, `test:`
Sécurité (à vérifier par le relecteur)
Menaces exigées par le sujet
[ ] Injection SQL : requêtes paramétrées (`setParameter()`), aucune concaténation de variables dans le DQL ou le SQL
[ ] XSS : sorties échappées dans Twig, pas de `|raw` injustifié, champs texte libres échappés
[ ] CSRF : jeton présent sur les formulaires et sur les actions sensibles (suppression, annulation, changement de statut)
Contrôle d'accès
[ ] Routes protégées par `access_control` ou `#[IsGranted]` selon le rôle (`ROLE_PATIENT`, `ROLE_ADMIN`)
[ ] Un patient ne peut pas accéder aux données d'un autre en changeant l'ID dans l'URL (Voter ou vérification du propriétaire)
[ ] Les entrées sont validées côté serveur (contraintes `Assert`), pas seulement côté navigateur
Spécifique au projet (cocher si concerné)
[ ] Les valeurs des énumérations (`StatutRendezVous`, `Allergie`) sont validées côté serveur
[ ] Upload : types MIME autorisés, taille maximale, renommage unique, fichier hors dossier exécutable
[ ] Rendez-vous : créneau revérifié côté serveur (indisponibilités, chevauchements, double réservation, dates passées)
[ ] Ordonnance : au moins une ligne, quantité et durée strictement positives, repas limité à `AVANT` ou `APRES`
[ ] Allergies : contrôle serveur entre le dossier du patient et les contre-indications du médicament
[ ] Données de santé : champs sensibles chiffrés, consultation journalisée (journal d'audit)
[ ] PDF : fichier stocké hors du dossier public, téléchargement par lien signé et temporaire
Tests effectués
<!-- Comment avez-vous vérifié ? Scénario testé, attaque simulée (IDOR, CSRF, upload refusé...) -->

Notes pour le relecteur
<!-- Points qui méritent attention, limites connues, décisions à discuter -->
Dépendances
<!-- Cette PR dépend-elle d'une autre PR ou d'un travail de l'autre binôme ? Sinon : aucune -->
Aucune