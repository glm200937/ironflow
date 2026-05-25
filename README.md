<div align="center">

# ⚡ IRONFLOW

### *The social fitness tracker built for lifters, by lifters.*

[![React Native](https://img.shields.io/badge/React_Native-0.74-61DAFB?style=flat-square&logo=react)](https://reactnative.dev)
[![Expo](https://img.shields.io/badge/Expo-51-000020?style=flat-square&logo=expo)](https://expo.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat-square&logo=typescript)](https://www.typescriptlang.org)
[![Supabase](https://img.shields.io/badge/Supabase-backend-3ECF8E?style=flat-square&logo=supabase)](https://supabase.com)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)
[![Status](https://img.shields.io/badge/Status-En_développement-orange?style=flat-square)]()

**IronFlow** est l'application de référence pour les pratiquants de musculation.  
Suivi d'entraînement avancé · Réseau social fitness · Analyse de progression · Gamification · IA

[Démo](#démo) · [Fonctionnalités](#fonctionnalités) · [Installation](#installation) · [Architecture](#architecture) · [Contribuer](#contribuer)

---

</div>

## Table des matières

- [Présentation](#présentation)
- [Fonctionnalités](#fonctionnalités)
- [Captures d'écran](#captures-décran)
- [Stack technique](#stack-technique)
- [Architecture du projet](#architecture-du-projet)
- [Installation](#installation)
- [Configuration](#configuration)
- [Base de données](#base-de-données)
- [Roadmap](#roadmap)
- [Contribuer](#contribuer)
- [Licence](#licence)

---

## Présentation

IronFlow est le **"Strava de la musculation"** : une plateforme sociale et technique pensée pour rendre le suivi d'entraînement aussi addictif qu'Instagram, aussi précis qu'une feuille Excel, et aussi motivant qu'un coach personnel.

L'objectif n°1 est simple : **faire revenir l'utilisateur tous les jours**. Pas par des dark patterns, mais parce que l'app est genuinement utile pendant une séance, et genuinement fun en dehors.

### Pourquoi IronFlow ?

Les apps de muscu existantes ont toutes le même problème : elles sont soit de bons trackers mais socialement mortes, soit des réseaux sociaux sans vraie valeur pour l'entraînement. IronFlow combine les deux avec une UX pensée pour quelqu'un entre deux séries — c'est-à-dire quelqu'un avec la capacité d'attention d'un grille-pain fatigué.

### Public cible

- Débutants cherchant à structurer leur progression
- Pratiquants intermédiaires voulant optimiser leur programme
- Athlètes avancés (powerlifters, bodybuilders) cherchant la précision
- Tous les 15–40 ans avec un abonnement salle

---

## Fonctionnalités

### V1 — Core (en cours)

#### 🏋️ Tracking d'entraînement
- Création de séances avec sélection d'exercices
- Enregistrement séries / répétitions / charges / RPE
- Techniques avancées : supersets, dropsets, rest-pause, séries dégressives, tempo, séries géantes
- Minuterie de repos automatique au marquage d'une série
- Chronomètre de séance
- Affichage de la **dernière performance** par exercice pendant la séance
- Suggestions automatiques d'augmentation de charge (surcharge progressive)

#### 👤 Profils utilisateur
- Photo, bio, niveau, salle habituelle
- Records personnels (DC, squat, deadlift, OHP, traction lestée + PRs custom)
- Statistiques de progression
- Badges et historique des séances
- Système abonnés / abonnements

#### ⚡ Feed social
- Publication automatique à la fin d'une séance
- Posts : séance terminée, PR battu, photo physique, vidéo d'exécution
- Interactions : likes, commentaires, partage, sauvegarde
- Stories d'activité récente

#### 🏆 Système de PRs
- Détection automatique : nouveau PR poids, répétitions, volume
- Animation et notification spéciale au dépassement
- Partage en un tap sur le feed

#### 🎮 Gamification
- Système XP et niveaux (XP gagné via séances, régularité, objectifs)
- Badges : 100 séances, squat 100kg, streak 30 jours, volume mensuel, etc.
- Classements : amis, salle, ville, pays, tranche d'âge, catégorie de poids

---

### V2 — Social & Défis

#### 🏠 Clubs & équipes
- Créer / rejoindre un club
- Chat d'équipe
- Classements et défis internes
- Séances partagées

#### 🎯 Défis communautaires
- Défis volume mensuel, nombre de séances, PR collectif, challenge salle
- Récompenses : badges, trophées, XP, skins profil

#### 🏢 Salles de sport
- Profil salle : fréquentation, classement membres, records salle, photos, avis
- Check-in avec géolocalisation
- Voir les amis présents en salle

---

### V3 — Intelligence

#### 🤖 IA & recommandations
- Détection de stagnation et proposition de surcharge progressive
- Détection de fatigue accumulée, suggestion de deload
- Génération de programmes selon objectif / matériel / fréquence / niveau
- Analyse de l'équilibre musculaire (radar)

#### ⌚ Intégrations
- Apple Watch / Wear OS
- Coach vocal pendant la séance
- Export données (CSV, PDF)

---

### V4 — Écosystème complet

- Analyse vidéo : correction du mouvement, estimation d'amplitude, analyse de posture
- Marketplace de coachs certifiés
- Intégration directe des salles partenaires
- IA complète avec plans de nutrition associés

---

## Stack technique

| Couche | Technologie | Pourquoi |
|---|---|---|
| Mobile | React Native + Expo | Cross-platform, DX excellent, OTA updates |
| Langage | TypeScript | Typage fort, moins de bugs runtime |
| Navigation | Expo Router (file-based) | Simple, performant, deep linking natif |
| State management | Zustand | Léger, simple, sans boilerplate Redux |
| Backend | Supabase | Auth, DB, Storage, Realtime, tout-en-un |
| Base de données | PostgreSQL (via Supabase) | Relationnel, performant, RLS natif |
| Authentification | Supabase Auth | Email/mdp + Google + Apple |
| Stockage médias | Supabase Storage | Vidéos, photos profil, thumbnails |
| Notifications push | Expo Notifications | Unified iOS/Android |
| Animations | React Native Reanimated 3 | 60 FPS, thread UI |
| UI Components | Custom + NativeWind | Tailwind en React Native |
| Tests | Jest + Testing Library | Unit + integration |

---

## Architecture du projet

```
ironflow/
├── app/                          # Expo Router — screens & navigation
│   ├── (auth)/                   # Groupe auth (login, register, reset)
│   │   ├── login.tsx
│   │   ├── register.tsx
│   │   └── forgot-password.tsx
│   ├── (tabs)/                   # Navigation principale (bottom tabs)
│   │   ├── _layout.tsx
│   │   ├── feed.tsx              # Feed social
│   │   ├── workout.tsx           # Tracker de séance actif
│   │   ├── progress.tsx          # Stats & graphiques
│   │   └── profile.tsx           # Profil utilisateur
│   ├── workout/
│   │   ├── new.tsx               # Nouvelle séance
│   │   ├── [id].tsx              # Détail séance
│   │   └── history.tsx           # Historique
│   ├── exercise/
│   │   ├── [id].tsx              # Détail exercice
│   │   └── library.tsx           # Bibliothèque d'exercices
│   ├── profile/
│   │   ├── [username].tsx        # Profil public
│   │   └── edit.tsx              # Édition profil
│   ├── social/
│   │   ├── post/[id].tsx         # Détail post
│   │   └── leaderboard.tsx       # Classements
│   └── _layout.tsx               # Root layout
│
├── src/
│   ├── components/               # Composants réutilisables
│   │   ├── ui/                   # Composants UI atomiques
│   │   │   ├── Button.tsx
│   │   │   ├── Card.tsx
│   │   │   ├── Avatar.tsx
│   │   │   ├── Badge.tsx
│   │   │   ├── Input.tsx
│   │   │   └── ...
│   │   ├── workout/
│   │   │   ├── SetRow.tsx        # Ligne d'une série
│   │   │   ├── ExerciseCard.tsx
│   │   │   ├── RestTimer.tsx
│   │   │   ├── WorkoutTimer.tsx
│   │   │   └── PRAnimation.tsx   # Animation nouveau PR
│   │   ├── feed/
│   │   │   ├── FeedCard.tsx
│   │   │   ├── StoryRow.tsx
│   │   │   └── PostActions.tsx
│   │   └── progress/
│   │       ├── VolumeChart.tsx
│   │       ├── MuscleRadar.tsx
│   │       └── HeatmapCalendar.tsx
│   │
│   ├── stores/                   # Zustand stores
│   │   ├── useAuthStore.ts       # Session utilisateur
│   │   ├── useWorkoutStore.ts    # Séance en cours
│   │   ├── useFeedStore.ts       # Cache feed social
│   │   └── useSettingsStore.ts   # Préférences
│   │
│   ├── services/                 # Appels Supabase
│   │   ├── auth.ts
│   │   ├── workouts.ts
│   │   ├── exercises.ts
│   │   ├── feed.ts
│   │   ├── profiles.ts
│   │   └── leaderboard.ts
│   │
│   ├── hooks/                    # Hooks custom
│   │   ├── useWorkout.ts         # Logique séance active
│   │   ├── usePR.ts              # Détection PRs
│   │   ├── useTimer.ts           # Timers (repos, séance)
│   │   └── useOffline.ts         # Gestion offline
│   │
│   ├── types/                    # Types TypeScript
│   │   ├── database.ts           # Types générés par Supabase
│   │   ├── workout.ts
│   │   ├── exercise.ts
│   │   └── user.ts
│   │
│   ├── utils/                    # Helpers
│   │   ├── formatters.ts         # Formatage poids, durée, etc.
│   │   ├── progression.ts        # Calculs surcharge progressive
│   │   ├── orm.ts                # Calcul 1RM (Epley, Brzycki)
│   │   └── constants.ts
│   │
│   └── lib/
│       └── supabase.ts           # Client Supabase configuré
│
├── supabase/
│   ├── migrations/               # Migrations SQL
│   ├── functions/                # Edge Functions (notifications, IA)
│   └── seed.sql                  # Données initiales (exercices)
│
├── assets/                       # Images, fonts, icons
├── app.json                      # Config Expo
├── tsconfig.json
├── package.json
└── .env.example
```

---

## Installation

### Prérequis

- Node.js 20+
- npm ou yarn
- Expo CLI : `npm install -g expo-cli`
- Compte [Supabase](https://supabase.com) (gratuit)
- iOS Simulator (Mac) ou Android Emulator, ou l'app **Expo Go** sur téléphone

### 1. Cloner le repo

```bash
git clone https://github.com/TON_USERNAME/ironflow.git
cd ironflow
```

### 2. Installer les dépendances

```bash
npm install
```

### 3. Configurer les variables d'environnement

```bash
cp .env.example .env
```

Remplis `.env` avec tes clés Supabase (voir [Configuration](#configuration)) :

```env
EXPO_PUBLIC_SUPABASE_URL=https://xxxx.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=eyJ...
```

### 4. Initialiser la base de données

Depuis le dashboard Supabase > SQL Editor, exécute les migrations dans l'ordre :

```bash
# Ou via Supabase CLI
supabase db push
```

### 5. Lancer l'app

```bash
# Démarrer Expo
npx expo start

# iOS
npx expo run:ios

# Android
npx expo run:android
```

---

## Configuration

### Supabase

1. Crée un nouveau projet sur [supabase.com](https://supabase.com)
2. Récupère `Project URL` et `anon public key` dans **Settings > API**
3. Active l'authentification Google et Apple dans **Authentication > Providers**
4. Configure le bucket de stockage `avatars` et `workout-media` dans **Storage**

### Variables d'environnement

| Variable | Description | Requis |
|---|---|---|
| `EXPO_PUBLIC_SUPABASE_URL` | URL du projet Supabase | ✅ |
| `EXPO_PUBLIC_SUPABASE_ANON_KEY` | Clé publique Supabase | ✅ |
| `EXPO_PUBLIC_APP_ENV` | `development` / `production` | ✅ |

---

## Base de données

### Schéma principal

```sql
-- Utilisateurs (étend auth.users de Supabase)
CREATE TABLE profiles (
  id           UUID PRIMARY KEY REFERENCES auth.users,
  username     TEXT UNIQUE NOT NULL,
  display_name TEXT,
  bio          TEXT,
  avatar_url   TEXT,
  weight_kg    NUMERIC,
  height_cm    INTEGER,
  gender       TEXT,
  birthdate    DATE,
  experience   TEXT CHECK (experience IN ('beginner', 'intermediate', 'advanced')),
  goal         TEXT,
  gym_id       UUID REFERENCES gyms(id),
  level        INTEGER DEFAULT 1,
  xp           INTEGER DEFAULT 0,
  created_at   TIMESTAMPTZ DEFAULT NOW()
);

-- Séances d'entraînement
CREATE TABLE workouts (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id     UUID NOT NULL REFERENCES profiles(id),
  title       TEXT,
  notes       TEXT,
  started_at  TIMESTAMPTZ NOT NULL,
  finished_at TIMESTAMPTZ,
  duration_s  INTEGER,
  volume_kg   NUMERIC,
  is_public   BOOLEAN DEFAULT true,
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

-- Exercices (bibliothèque globale + custom)
CREATE TABLE exercises (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name            TEXT NOT NULL,
  muscle_primary  TEXT NOT NULL,
  muscles_secondary TEXT[],
  equipment       TEXT,
  difficulty      TEXT CHECK (difficulty IN ('beginner', 'intermediate', 'advanced')),
  instructions    TEXT,
  video_url       TEXT,
  is_custom       BOOLEAN DEFAULT false,
  created_by      UUID REFERENCES profiles(id),
  created_at      TIMESTAMPTZ DEFAULT NOW()
);

-- Séries (le cœur de l'app)
CREATE TABLE sets (
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  workout_id   UUID NOT NULL REFERENCES workouts(id) ON DELETE CASCADE,
  exercise_id  UUID NOT NULL REFERENCES exercises(id),
  set_number   INTEGER NOT NULL,
  reps         INTEGER,
  weight_kg    NUMERIC,
  rpe          NUMERIC CHECK (rpe BETWEEN 1 AND 10),
  tempo        TEXT,                -- ex: "3010"
  set_type     TEXT DEFAULT 'normal', -- normal, warmup, dropset, etc.
  rest_s       INTEGER,
  completed_at TIMESTAMPTZ
);

-- Records personnels
CREATE TABLE personal_records (
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id      UUID NOT NULL REFERENCES profiles(id),
  exercise_id  UUID NOT NULL REFERENCES exercises(id),
  weight_kg    NUMERIC,
  reps         INTEGER,
  estimated_1rm NUMERIC,
  set_id       UUID REFERENCES sets(id),
  achieved_at  TIMESTAMPTZ NOT NULL,
  UNIQUE (user_id, exercise_id)
);

-- Social : suivis
CREATE TABLE follows (
  follower_id  UUID NOT NULL REFERENCES profiles(id),
  following_id UUID NOT NULL REFERENCES profiles(id),
  created_at   TIMESTAMPTZ DEFAULT NOW(),
  PRIMARY KEY (follower_id, following_id)
);

-- Posts du feed
CREATE TABLE posts (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id     UUID NOT NULL REFERENCES profiles(id),
  workout_id  UUID REFERENCES workouts(id),
  type        TEXT NOT NULL, -- workout, pr, photo, video
  content     TEXT,
  media_url   TEXT,
  likes_count INTEGER DEFAULT 0,
  created_at  TIMESTAMPTZ DEFAULT NOW()
);

-- Likes
CREATE TABLE likes (
  user_id    UUID NOT NULL REFERENCES profiles(id),
  post_id    UUID NOT NULL REFERENCES posts(id) ON DELETE CASCADE,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  PRIMARY KEY (user_id, post_id)
);

-- Commentaires
CREATE TABLE comments (
  id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  post_id    UUID NOT NULL REFERENCES posts(id) ON DELETE CASCADE,
  user_id    UUID NOT NULL REFERENCES profiles(id),
  content    TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### Row Level Security (RLS)

Toutes les tables ont RLS activé. Exemples de politiques :

```sql
-- Un utilisateur ne peut voir que son propre profil complet
-- mais les profils publics sont lisibles par tous
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Profils publics lisibles" ON profiles FOR SELECT USING (true);
CREATE POLICY "Modifier son propre profil" ON profiles FOR UPDATE USING (auth.uid() = id);

-- Séances : public si is_public = true, sinon seulement le propriétaire
CREATE POLICY "Voir séances publiques" ON workouts FOR SELECT
  USING (is_public = true OR auth.uid() = user_id);
```

---

## Roadmap

```
V1 — Core MVP (en cours)
├── ✅ Maquette UI / Prototype
├── 🔄 Setup projet React Native + Expo
├── 🔄 Authentification (email, Google, Apple)
├── ⏳ Tracking séance (séries, reps, charges)
├── ⏳ Bibliothèque d'exercices (seed ~300 exercices)
├── ⏳ Profil utilisateur + PRs automatiques
├── ⏳ Feed social basique
└── ⏳ Notifications push

V2 — Social & Gamification
├── ⏳ Clubs et équipes
├── ⏳ Défis communautaires
├── ⏳ Système de salles de sport
├── ⏳ Classements (amis, ville, pays)
└── ⏳ Badges et achievements avancés

V3 — Intelligence & Intégrations
├── ⏳ IA : détection stagnation + suggestions
├── ⏳ Génération de programmes personnalisés
├── ⏳ Apple Watch / Wear OS
└── ⏳ Coach vocal

V4 — Écosystème
├── ⏳ Analyse vidéo (posture, amplitude)
├── ⏳ Marketplace coachs
└── ⏳ Intégration salles partenaires
```

---

## Contribuer

Les contributions sont les bienvenues ! Voici comment participer :

### Setup développement

```bash
# Fork le repo, puis :
git clone https://github.com/TON_USERNAME/ironflow.git
git checkout -b feature/ma-fonctionnalite
```

### Conventions

**Branches :**
- `feature/nom-feature` — nouvelle fonctionnalité
- `fix/nom-bug` — correction de bug
- `chore/tâche` — maintenance, config

**Commits (Conventional Commits) :**
```
feat: ajouter minuterie de repos configurable
fix: corriger calcul 1RM sur OHP
chore: mettre à jour dépendances Expo
```

**Code :**
- TypeScript strict (pas de `any`)
- Composants fonctionnels uniquement
- Props typées avec interfaces
- Hooks custom pour la logique métier (pas dans les composants)

### Pull Requests

1. Une PR = une fonctionnalité
2. Describe clairement ce que ça fait et pourquoi
3. Screenshots/vidéo si changement UI
4. Tests si logique métier

---

## Licence

MIT — voir [LICENSE](LICENSE)

---

<div align="center">

Fait avec 🏋️ et trop de caféine

**[ironflow.app](https://ironflow.app)** · [@ironflow](https://twitter.com/ironflow)

</div>
