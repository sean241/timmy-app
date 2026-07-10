# Inventaire fonctionnel — Application Timmy

*Analyse du code effectif (pas des commentaires ni des noms de fichiers), réalisée le 2026-07-10.*
*Timmy est une application SaaS de gestion RH / pointage pour PME africaines (BTP, commerce...), avec un portail admin Next.js + Supabase, et une "kiosque" tablette pour le pointage des employés (PIN, photo), fonctionnant en mode hors-ligne (Dexie/IndexedDB) avec synchronisation.*

Légende des statuts :
- ✅ **COMPLET** — le code lit/écrit réellement des données en base et produit l'effet attendu.
- 🟡 **PARTIEL** — l'interface existe et écrit parfois en base, mais le réglage n'est jamais relu/appliqué ailleurs, ou seule une partie du flux fonctionne.
- 🔴 **SIMULÉ / MOCK** — données en dur, `setTimeout` qui fait semblant, `console.log` à la place d'un vrai appel, bouton sans `onClick`, ou fichier orphelin jamais utilisé.

---

## BLOC 1 — Ce qui fonctionne réellement aujourd'hui

### Authentification & création de compte
| Fonctionnalité | Description utilisateur | Emplacement | Statut |
|---|---|---|---|
| Connexion email/mot de passe | L'utilisateur se connecte et est redirigé vers l'onboarding (s'il n'a pas d'organisation) ou le dashboard | `app/admin/page.tsx` → `handleLogin` | ✅ |
| Protection des routes `/admin/*` | Redirige les visiteurs non connectés vers la page de login, et les connectés loin de la page de login | `middleware.ts` → `middleware()` | ✅ |
| Inscription manager (création de compte) | Un nouveau manager crée un compte avec nom/email/téléphone/mot de passe | `app/admin/signup/page.tsx` → `handleManagerSubmit` (appelle `supabase.auth.signUp`) | ✅ (la création de compte est réelle — voir bloc 2 pour la vérification par SMS qui est fausse) |
| Assistant d'onboarding (3 étapes) | Après inscription : infos entreprise → premier site → PIN du manager, provisionne tout via une fonction Postgres | `app/admin/onboarding/page.tsx` → `handleSubmit`, appelle le RPC `create_organization_for_user` (`supabase/schema.sql`) | ✅ |
| Mot de passe oublié — demande | L'utilisateur saisit son email et reçoit un lien de réinitialisation | `app/admin/forgot-password/page.tsx` → `handleSubmit` (`supabase.auth.resetPasswordForEmail`) | ✅ |
| Mot de passe oublié — nouveau mot de passe | Définit un nouveau mot de passe depuis le lien reçu | `app/admin/update-password/page.tsx` → `handleSubmit` (`supabase.auth.updateUser`) | ✅ |

### Tableau de bord
| Fonctionnalité | Description | Emplacement | Statut |
|---|---|---|---|
| KPIs temps réel (présents, retards, absents, kiosques en ligne, heures planifiées) | Calculés à partir des shifts, pointages et heartbeats des kiosques du jour | `app/admin/(portal)/dashboard/page.tsx` → `fetchDashboardData` | ✅ |
| Fil d'activité en direct (derniers pointages) | Liste des derniers pointages avec statut à l'heure / en retard / sortie | même fichier | ✅ |
| Répartition par site | Carte par site avec présents/planifiés/retards | même fichier | ✅ |
| Alertes système (kiosques hors-ligne, retards, anomalies) | Générées dynamiquement à partir des données réelles | même fichier | ✅ |
| Écran d'accueil "onboarding vide" | Guide les 4 premières étapes si aucun employé n'existe encore | même fichier | ✅ |

### Employés
| Fonctionnalité | Description | Emplacement | Statut |
|---|---|---|---|
| Création / édition d'un employé | Formulaire complet (nom, poste, téléphone, email, site, PIN) | `app/admin/(portal)/employees/page.tsx` → `handleSave` | ✅ |
| Archivage / désarchivage | Désactive un employé sans le supprimer | même fichier → `handleArchive` | ✅ |
| Photo (webcam ou upload) | Capture ou upload d'une photo de profil, stockée sur Supabase Storage | même fichier → `capturePhoto`, `handleFileUpload` | ✅ |
| Import Excel/CSV en masse | Mapping de colonnes, détection de doublons, génération auto de PIN, import réel en base | même fichier → `analyzeFile`, `processMapping`, `confirmImport` | ✅ |
| Génération/affichage du PIN | PIN à 4 chiffres, génération aléatoire, masquage/affichage | même fichier → `generatePin`, `togglePinReveal` | ✅ |
| Badge employé (QR code) imprimable | Génère un badge avec QR code (ID employé) téléchargeable en PNG | même fichier → modal badge, `handleDownloadBadge` | ✅ |
| Suivi de vérification WhatsApp | Bascule manuelle "vérifié/non vérifié", horodatage en base | même fichier → `handleVerifyWhatsapp` | ✅ (vérification **manuelle** par le manager, pas de vérification automatique du numéro) |

### Planning (plannings/shifts)
| Fonctionnalité | Description | Emplacement | Statut |
|---|---|---|---|
| Création/édition/suppression de shifts | Glisser-déposer, formulaire, calcul auto des jours | `app/admin/(portal)/planning/page.tsx` → `handleSaveNewShift`, `handleDeleteShift` | ✅ |
| Glisser-déposer de shifts et de modèles | Déplace un shift entre employés/jours, ou applique un modèle (Ouverture/Standard/Fermeture) | même fichier → `handleDrop`, `handleDragStart` | ✅ |
| Détection de conflits (chevauchement, repos < 11h, amplitude > 13h) | Calcul réel à partir des horaires enregistrés | même fichier → `updateEmployeeState` | ✅ |
| "Bourse aux shifts" (shifts non-assignés) | Ligne dédiée avec un employé fictif "Postes à pourvoir" auto-créé | même fichier | ✅ |
| Copie de planning vers d'autres semaines | Duplique tous les shifts affichés vers les semaines sélectionnées | même fichier → `handleCopySchedule` | ✅ |
| Remplissage magique ("Quick Fill") | Complète automatiquement une semaine standard 8h-17h pour un employé | même fichier → `handleQuickFill` | ✅ |
| Publication du planning (DRAFT → PUBLISHED) | Change le statut des shifts en base | même fichier → `handlePublish` | ✅ (le **changement de statut** est réel — voir bloc 2 : aucune notification email/WhatsApp n'est réellement envoyée aux employés malgré les cases à cocher) |
| Impression | Mise en page dédiée à l'impression | même fichier → `handlePrint` | ✅ |

### Pointages (Time Entries)
| Fonctionnalité | Description | Emplacement | Statut |
|---|---|---|---|
| Consultation des pointages | Liste jointe employés/sites/kiosques avec photo de preuve | `app/admin/(portal)/time-entries/page.tsx` → `fetchLogs` | ✅ |
| Correction manuelle d'un pointage | Modifie heure/type/site avec motif obligatoire, marque `is_manual_entry` | même fichier → `handleManualEntrySave` | ✅ |
| Détection d'anomalies (oubli de sortie) + correction en 1 clic | Repère les employés n'ayant pas badgé leur sortie la veille | même fichier | ✅ |
| Bandeau des absences/retards du jour | Basé sur les shifts réels et les heures par défaut de l'organisation | même fichier | ✅ |
| Filtres (recherche, période, site) | Filtrage réel sur les données chargées | même fichier | ✅ |
| Vue feuille de temps & synthèse par employé | Agrège les logs bruts (première entrée, dernière sortie, pause auto, heures sup.) | même fichier | ✅ |
| Verrouillage de période de paie | Écrit un vrai statut `LOCKED` dans `payroll_periods` | même fichier → `handleValidatePeriod` | 🟡 le verrou est persisté mais **n'empêche pas réellement** la modification des entrées (`handleManualEntrySave` ne vérifie pas `isPeriodLocked`) |
| Export Excel (logs / feuilles de temps / synthèse) | Génère un vrai fichier `.xlsx` via la librairie `xlsx` | même fichier → `handleExport` | ✅ |

### Sites & Kiosques (terminaux)
| Fonctionnalité | Description | Emplacement | Statut |
|---|---|---|---|
| Création/édition/archivage de site | Nom, ville, adresse | `app/admin/(portal)/sites/page.tsx` | ✅ (le fuseau horaire affiché n'est pas persisté — voir bloc 2) |
| Création d'un kiosque + code d'appairage | Génère un code à 6 caractères stocké dans `kiosks.pairing_code` | `app/admin/(portal)/terminals/page.tsx` → `handleSubmit`, `generatePairingCode` | ✅ |
| Régénération du code d'appairage | Remet le kiosque en attente d'appairage | même fichier → `handleRegenerateCode` | ✅ |
| Révocation d'un kiosque | Passe le statut à `REVOKED`, masqué de la liste | même fichier → `handleDelete` | ✅ |
| Statut en ligne/hors-ligne | Calculé à partir du dernier `last_heartbeat_at` réel | même fichier | ✅ |
| Exigence "photo obligatoire" au pointage | Réglage persistant, réellement appliqué côté kiosque | même fichier + `app/kiosk/page.tsx` | ✅ |
| Appairage d'une tablette (côté kiosque) | Saisie du code à 6 caractères pour lier l'appareil à un site/organisation | `app/site-setup/page.tsx` → `handleSubmit`, `app/actions/kiosk.ts` → `verifyKioskCode` | ✅ |
| Réinitialisation complète de l'appareil ("Danger Reset") | Vide toutes les données locales (Dexie, localStorage) | `app/site-setup/page.tsx` → `handleReset` | ✅ |

### Kiosque de pointage (tablette)
| Fonctionnalité | Description | Emplacement | Statut |
|---|---|---|---|
| Saisie du code PIN | Identification de l'employé sur clavier tactile, fonctionne hors-ligne | `app/kiosk/page.tsx` → `checkPin` | ✅ |
| Capture photo au pointage | Photo prise via webcam, uploadée sur le bucket sécurisé | `app/kiosk/page.tsx`, `app/actions/sync.ts` → `pushKioskLogs` | ✅ |
| File d'attente hors-ligne + synchronisation | Les pointages sont stockés localement (Dexie) puis synchronisés dès que la connexion revient | `app/kiosk/page.tsx` → `handleClock`, `handleSync` | ✅ |
| Bascule multi-terminaux | Un même appareil peut être appairé à plusieurs sites/terminaux et basculer sans ré-appairage | `app/kiosk/page.tsx` → `handleSwitchTerminal` | ✅ |

### Réglages (Settings)
| Fonctionnalité | Description | Emplacement | Statut |
|---|---|---|---|
| Infos entreprise & logo | Nom, secteur, devise, fuseau, logo (upload réel) | `settings/components/GeneralSettings.tsx` → `handleSave`, `handleLogoUpload` | ✅ |
| Règles de pointage (tolérance retard, seuils heures sup., pause auto) | Écrites en base **et réellement utilisées** ailleurs (dashboard, pointages, planning) | `GeneralSettings.tsx` ; consommé dans `dashboard/page.tsx`, `time-entries/page.tsx`, `planning/page.tsx` | ✅ (uniquement `tolerance_minutes`, `overtime.weekly_threshold`, `auto_break.duration_minutes` sont réellement lus — le reste est en bloc 2) |
| Invitation d'un membre d'équipe | Envoie un vrai email d'invitation via Resend + lien Supabase | `settings/components/TeamSettings.tsx` → `handleInvite`, `app/actions/invite.ts` | ✅ |
| Renvoi d'invitation | Renvoie le même email réel | `TeamSettings.tsx` → `handleResendInvite` | ✅ |
| Liste des membres | Lecture réelle de la table `profiles` | `TeamSettings.tsx` → `fetchTeam` | ✅ |
| Informations de profil (nom, téléphone, avatar) | Écriture réelle dans `profiles`, upload d'avatar | `settings/components/ProfileSettings.tsx` → `handleSave`, `handleAvatarUpload` | ✅ |
| Changement de mot de passe | `supabase.auth.updateUser` réel | `ProfileSettings.tsx` | ✅ |
| Changement de langue (FR/EN) | Bascule réellement toute l'interface, persisté en `localStorage` | `ProfileSettings.tsx` + `app/context/LanguageContext.tsx` | ✅ |
| Journaux système (System Logs) | Lecture réelle de la table `app_logs`, recherche fonctionnelle | `settings/components/SystemLogs.tsx` → `fetchLogs` | ✅ (mais très peu d'évènements de l'app appellent réellement le logger — voir bloc 2) |
| Export des journaux (JSON) | Téléchargement réel des données affichées | `SystemLogs.tsx` → `handleExport` | ✅ |

### Infrastructure partagée
| Fonctionnalité | Description | Emplacement | Statut |
|---|---|---|---|
| Système de traduction FR/EN | Dictionnaire complet (~1100 clés par langue), utilisé dans toute l'app | `lib/translations.ts` + `LanguageContext.tsx` | ✅ |
| Upload & URLs sécurisées (Supabase Storage) | Upload de fichiers, génération de liens signés temporaires pour les photos de preuve | `lib/storage.ts`, `app/actions/storage.ts` | ✅ |
| Journalisation applicative (`app_logs`) | Écrit réellement en base (pas juste `console.log`) | `lib/logger.ts` | ✅ |
| Rapport quotidien automatique (cron) | Calcule présents/absents/retards de la veille par organisation et envoie un email HTML via Resend, planifié via Vercel Cron | `app/api/cron/daily-report/route.ts`, `vercel.json` | ✅ (avec réserve : en dev, ou si aucun profil OWNER n'est trouvé, l'email part vers une adresse de test codée en dur, et l'expéditeur utilise le domaine bac-à-sable de Resend) |
| Barre de navigation (Sidebar), Toast, Tooltip, PageContainer | Composants UI génériques fonctionnels | `components/Sidebar.tsx`, `Toast.tsx`, `Tooltip.tsx`, `PageContainer.tsx` | ✅ |
| Pages 404 / erreur / chargement | Pages spéciales Next.js complètes et traduites | `app/not-found.tsx`, `app/error.tsx`, `app/loading.tsx` | ✅ |
| FAQ de la landing page | Accordéon statique fonctionnel | `app/page.tsx` | ✅ (contenu statique, pas de backend nécessaire) |
| Pages légales (CGU, mentions légales, confidentialité) | Contenu réel et propre au produit (pas du lorem ipsum) | `app/legal/*` | 🟡 contenu réel mais incomplet — voir bloc 2 |

---

## BLOC 2 — Ce qui est présent dans le code mais pas (encore) opérationnel

### Module "Rapports & Paie" — entièrement simulé
| Fonctionnalité | Description affichée | Emplacement | Statut | Preuve |
|---|---|---|---|---|
| Tableau de paie, KPIs (heures totales, heures sup., masse salariale estimée) | — | `app/admin/(portal)/reports/page.tsx` | 🔴 | Toute la page fonctionne sur un tableau `INITIAL_ENTRIES` codé en dur (4 employés fictifs), zéro appel Supabase dans tout le fichier |
| Saisie des acomptes | — | même fichier → `handleAdvanceChange` | 🔴 | Modifie uniquement l'état React local, rien n'est sauvegardé |
| Clôture de période | — | même fichier → `togglePeriodStatus` | 🔴 | Bascule un booléen local, aucun effet réel |
| Export Excel / Bulletin PDF / CSV Mobile Money | — | même fichier → `handleExport` | 🔴 | Le code est littéralement `console.log("Exporting..."); // Implement actual export logic here` — aucun fichier n'est jamais généré |
| Sélecteur de période / recherche / filtre | — | même fichier | 🔴 | Boutons sans `onClick`, champ de recherche sans `onChange` — décoratifs |

### Module "Facturation" (Billing) — entièrement simulé
| Fonctionnalité | Emplacement | Statut | Preuve |
|---|---|---|---|
| Affichage du plan, barres d'usage, historique de factures | `settings/components/BillingSettings.tsx` | 🔴 | Chiffres codés en dur dans le JSX (`current={12} max={30}`), aucune requête |
| Changement de plan / contact commercial | même fichier | 🔴 | Boutons Starter/Pro sans `onClick`; le bouton Entreprise affiche juste un toast local |
| Déclaration de paiement Mobile Money (Airtel) | même fichier → `handleSubmitProof` | 🔴 | `setTimeout` commenté `// Simulate API call`, le fichier de preuve n'est jamais uploadé |
| Édition des informations de facturation (NIF, RCCM...) | même fichier → `handleSaveBilling` | 🔴 | Même schéma : `setTimeout` simulé, rien n'est persisté |
| Moyen de paiement (carte "•••• 4242") | même fichier | 🔴 | Numéro codé en dur, boutons sans `onClick` |

### Module "Intégrations" — entièrement simulé
| Fonctionnalité | Emplacement | Statut | Preuve |
|---|---|---|---|
| WhatsApp, Google Sheets, Sage Paie, SMS, Google Drive, Outlook, Google Calendar | `settings/components/IntegrationSettings.tsx` | 🔴 | Un commentaire du développeur dans le code dit explicitement qu'il simule les données ; quotas, "dernière synchro", statuts affichés sont fabriqués. La bascule écrit bien un booléen en base pour whatsapp/google_sheets/calendar, mais aucun appel réel vers une API tierce n'existe, et rien d'autre dans l'app ne relit ces valeurs |
| Accès API (doc / génération de clé) | même fichier | 🔴 | Boutons sans `onClick`, aucun endpoint de génération de clé |

### Réglages persistés mais jamais appliqués (paramétrage "fantôme")
| Fonctionnalité | Emplacement | Statut | Preuve |
|---|---|---|---|
| Alertes (retard, départ anticipé, absence, appareil hors-ligne) | `NotificationSettings.tsx` | 🟡 | Écriture réelle en base, mais **aucun** cron/job/fonction ne relit ces valeurs pour déclencher une vraie alerte |
| Rapports automatiques (digest quotidien/hebdo) & communications employés (envoi planning, rappel de shift) | `NotificationSettings.tsx` | 🟡 | Idem — persisté, jamais consommé nulle part dans le code |
| Cycle et format de paie (mensuel/quinzaine, XLSX/CSV/PDF) | `GeneralSettings.tsx` | 🟡 | Persisté, mais aucun export planifié ne s'appuie dessus |
| Règle d'arrondi des horaires, activation/seuil de la pause auto | `GeneralSettings.tsx` | 🟡 | Seule la *durée* de la pause auto est réellement utilisée (planning) ; l'activation et le seuil ne sont lus nulle part |
| Paramètres de planning (début de semaine, jours ouvrés, plage nuit) | `GeneralSettings.tsx` | 🟡 | Persisté, aucune logique de planning/pointage ne les applique |
| Feature flags (`beta_access`, `allow_geofencing`) | `types/settings.ts` | 🔴 | Aucun contrôle dans l'UI pour les modifier ; valeurs par défaut jamais lues ailleurs |

### Géolocalisation / Géofencing — absent
| Fonctionnalité | Emplacement | Statut | Preuve |
|---|---|---|---|
| Rayon autorisé pour pointer (geofencing) | `sites/page.tsx` (champ de formulaire) | 🔴 | Le contrôle est un `<div>` non cliquable avec un badge "Bientôt" ; les colonnes `gps_lat`/`gps_lng` existent dans le schéma SQL mais ne sont ni écrites ni lues nulle part, y compris côté kiosque au moment du pointage |

### Scan de badge / signature électronique — présents dans la base, jamais branchés
| Fonctionnalité | Emplacement | Statut | Preuve |
|---|---|---|---|
| Scan de badge obligatoire | `terminals/page.tsx` (case à cocher désactivée, "Bientôt") | 🔴 | Colonne `require_badge_scan` existe et est même récupérée par `fetchKioskConfig`, mais `app/kiosk/page.tsx` ne la lit jamais — aucune UI de scan (QR/NFC) n'existe |
| Signature tactile obligatoire | `terminals/page.tsx` (idem) | 🔴 | Même schéma que le scan de badge — colonne `require_signature` fantôme |
| QR code pour l'appairage kiosque | attendu sur `terminals/page.tsx` | 🔴 | Le modal d'appairage n'affiche qu'un code texte à 6 caractères ; aucune librairie de QR code n'est utilisée dans ce flux |
| Code d'activation affiché sur la fiche "Site" | `sites/page.tsx` | 🔴 | Valeur fictive calculée (`site.id.substring(0,8)`), commentée `// Add mock activation code for UI`, sans rapport avec le vrai `kiosks.pairing_code` |
| Bouton "Synchroniser" un terminal | `terminals/page.tsx` → `handleSync` | 🔴 | Ne fait que recharger la liste depuis la base avec un délai artificiel de 600ms pour l'effet visuel — n'envoie aucune commande réelle à la tablette |

### Suppression de membre d'équipe
| Fonctionnalité | Emplacement | Statut | Preuve |
|---|---|---|---|
| Retirer un membre de l'organisation | `TeamSettings.tsx` → `handleDeleteMember` | 🔴 | Le code d'appel Supabase est commenté, un toast "fonctionnalité à venir" s'affiche à la place |

### Vérification téléphonique à l'inscription
| Fonctionnalité | Emplacement | Statut | Preuve |
|---|---|---|---|
| Envoi/validation d'un code OTP par SMS lors de l'inscription | `app/admin/signup/page.tsx` → `handleSendOtp`/`handleVerifyOtp` | 🔴 | Aucun SMS n'est envoyé : un code à 6 chiffres est généré côté client et affiché dans une `alert()` du navigateur — trivialement contournable |
| Inscription "Je suis employé" | `app/admin/signup/page.tsx` | 🔴 | Affiche un simple écran renvoyant vers le manager, sans formulaire ni appel Supabase |

### Contrôle d'accès par rôle (RBAC)
| Fonctionnalité | Emplacement | Statut | Preuve |
|---|---|---|---|
| Permissions différenciées OWNER / MANAGER / ACCOUNTANT / EMPLOYEE_RO | `components/Sidebar.tsx`, `TopNav.tsx` | 🔴 | Le rôle n'est utilisé nulle part pour restreindre la navigation ou les actions côté interface — tous les membres connectés voient le même portail admin complet (la sécurité réelle, si elle existe, ne peut venir que des règles RLS Postgres, situées hors de ces fichiers) |

### Support & feedback
| Fonctionnalité | Emplacement | Statut | Preuve |
|---|---|---|---|
| Envoi d'une demande de support | `components/SupportModal.tsx` → `handleSubmit` | 🔴 | `setTimeout` de 1,5s puis `console.log` — aucune donnée n'est enregistrée ni envoyée |
| Envoi d'un feedback (note + message) | `components/FeedbackModal.tsx` → `handleSubmit` | 🔴 | Commentaire explicite `// TODO: Actually save to Supabase or send email`, `console.log` uniquement |
| Aide / FAQ dans le portail admin | `app/admin/(portal)/help/page.tsx` | 🟡 | Recherche fonctionnelle mais sur du contenu 100% statique (traductions), pas de vraie base de connaissances |

### Programme de parrainage
| Fonctionnalité | Emplacement | Statut | Preuve |
|---|---|---|---|
| Génération du lien de parrainage | `app/admin/(portal)/refer/page.tsx` | 🟡 | Le lien est réel (basé sur l'ID d'organisation réel), copie/partage fonctionnels |
| Statistiques de parrainage (parrainés, en attente, gains) | même fichier | 🔴 | Codées en dur à 0, commentaire `{/* STATS CARD (Static for now) */}`. Aucune table ne trace les conversions, et le paramètre `?ref=` n'est consommé nulle part à l'inscription |

### Page publique (landing page)
| Fonctionnalité | Emplacement | Statut | Preuve |
|---|---|---|---|
| Modal de réservation de démo | `app/page.tsx` → `BookingModal` | 🔴 | Aucun appel réseau dans tout le composant ; le créneau et l'email de confirmation ("lien Google Meet envoyé") sont purement fictifs |
| Simulateur de coût des retards / "tarifs" | `app/page.tsx`, section `id="tarifs"` | 🔴 | Simple calcul marketing (`heures × 30j × taux`), sans lien avec de vrais plans tarifaires |
| Tous les boutons "Démarrer l'essai gratuit" | `app/page.tsx` | 🔴 | Ouvrent tous la même modale de démo fictive — aucun vrai formulaire d'inscription self-service |
| Logos clients / preuve sociale ("+200 sites") | `app/page.tsx` | 🔴 | Simples `<div>` avec du texte, pas de vrais logos/références vérifiables |
| Assistant IA WhatsApp (génération de message) | `landingpage.tsx` (fichier dupliqué, non routé) | 🔴 | Clé API vide en dur (`const apiKey = ""`), et le fichier entier n'est de toute façon jamais importé par l'application réelle |

### Fichiers orphelins / morts (jamais utilisés par l'application réelle)
| Élément | Emplacement | Statut | Preuve |
|---|---|---|---|
| `landingpage.tsx` (racine du repo) | racine | 🔴 | Copie quasi-doublon de `app/page.tsx`, jamais importée — `grep` ne trouve aucune référence |
| `WelcomeEmail.tsx` | racine | 🔴 | Template email jamais envoyé, contient même une erreur de syntaxe JS |
| `ResetPasswordEmail.tsx` | racine | 🔴 | Jamais importé — le vrai flux de reset utilise les emails intégrés de Supabase |
| `Mail_Bienvenue_CEO.txt` | racine | 🔴 | Brouillon de texte avec placeholder `[Prénom]`, jamais branché à un envoi |
| `lib/seed.ts` (`seedEmployees`) | `lib/seed.ts` | 🔴 | Jamais importé/appelé nulle part dans le code |
| `app/admin/(portal)/test-storage/page.tsx` | portail admin | 🔴 | Page de debug interne (génération d'URL signée) non liée dans la navigation, mais toujours accessible via son URL directe une fois connecté |
| `supabase/storage.sql` vs `scripts/setup-storage.mjs` | `supabase/`, `scripts/` | 🟡 | Le fichier SQL crée un bucket `company-logos` qui ne correspond pas aux buckets réellement utilisés par le code (`public-assets`, `secure-logs`, créés par le script Node) — script SQL obsolète |
| Page "Maintenance" du kiosque | `app/maintenance/page.tsx` | 🟡 / 🔴 | Verrou PIN codé en dur (`"0000"`) ; la purge des logs locaux et la déconnexion sont réelles, mais le bouton "Synchroniser" est explicitement commenté `// Simulation of sync` avec un faux délai de 2 secondes |
| Barre de recherche et icônes calendrier/cadeau du header | `components/TopNav.tsx` | 🔴 | Aucun `onChange`/`onClick` — purement décoratifs |
| Connexion sociale Google/LinkedIn, case "Se souvenir de moi" | `app/admin/page.tsx` | 🔴 | Boutons sans handler ; la case à cocher est capturée en état mais jamais utilisée |

---

## Synthèse

**Le cœur métier fonctionne réellement** : authentification, onboarding, gestion des sites/employés/kiosques, planning avec détection de conflits, pointage hors-ligne avec synchronisation, correction des pointages, réglages généraux/équipe/profil, et le rapport quotidien automatique par email.

**Trois zones sont des coquilles vides côté produit** : le module Paie/Rapports (`/admin/reports`, volontairement marqué "Bientôt" dans la sidebar), la Facturation, et les Intégrations tierces — les trois sont pilotés par des données 100% fictives et des simulations `setTimeout`.

**Plusieurs fonctionnalités "à moitié construites"** créent un risque de confusion pour l'utilisateur final : des réglages qui se sauvegardent avec succès (notifications, règles d'arrondi, paramètres de planning) mais qui n'ont ensuite **aucun effet réel** ailleurs dans l'application, ainsi que des cases à cocher visiblement désactivées mais dont la colonne base de données existe déjà (scan badge, signature, géofencing) — signe d'un roadmap produit anticipée dans le schéma mais pas encore implémentée côté logique.

**Nettoyage à prévoir** : plusieurs fichiers (page landing dupliquée, templates d'emails, script de seed, page de debug storage) ne sont plus branchés à rien et devraient être supprimés ou clairement isolés avant mise en production.
