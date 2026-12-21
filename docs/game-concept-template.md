# Game Concept: Project Tail Wags

> **How to use this template.** The game stakeholder fills in each section. It is a high-level concept, not a full design: short answers are better than long ones, and "TBD" is an acceptable answer if you add what you need to find out. The italic prompts under each heading are there to guide you. Delete them as you go if you like.
>
> This document is the input to the detailed Game Design Document (GDD), which will be written in `docs/` once this is complete.

| | |
|---|---|
| **Stakeholder** | Dorcas |
| **Date** | 20 Dec 2026 |
| **Status** | In review |

---

## 1. Working Title

*Your game's title should communicate the gameplay and the style of the game.*

<!-- Answer here -->

## 2. Concept Statement

*The game in a tweet: one or two sentences at most that say what the game is and why it's fun.*

<!-- Answer here -->

## 3. Genre(s)

*A single genre is clearer but often less interesting. Genre combinations can be risky. Beware of "tired" genres.*

- **Primary genre:**
- **Secondary genre (optional):**
- **Why this choice:**

## 4. Target Audience

*Motivations and relevant interests; potentially age, gender, etc.; and the desired ESRB rating for the game.*

- **Who they are:**
- **What motivates them:**
- **Related interests / games they already play:**
- **Age range:**
- **Desired ESRB rating:**

## 5. Unique Selling Points

*Critically important. What makes your game stand out? How is it different from all other games?*

1.
2.
3.

## 6. Player Experience and Game POV

*Who is the player? What is the setting? What is the fantasy the game grants the player? What emotions do you want the player to feel? What keeps the player engaged for the duration of their play?*

- **Who the player is:**
- **Point of view** (top-down, side-on, first-person, etc.):
- **Setting:**
- **Player fantasy:**
- **Target emotions:**
- **What keeps them playing:**

## 7. Visual and Audio Style

*What is the "look and feel" of the game? How does this support the desired player experience? What concept art or reference art can you show to give the feel of the game?*

**Art foundation.** The game is built on [ragTech Pixel Kit](https://github.com/ragTechDev/pixel-kit): `@ragtechdev/pixel-sprites` supplies the art (maps, tiles, objects, avatars) and `@ragtechdev/pixel-engine` supplies the runtime. The look is therefore **pixel art within the kit's existing palette and tile set**. Players choose from fixed masks and fixed palettes; no user-supplied art. Guides: <https://ragtechdev.github.io/pixel-kit/#/docs/start>.

- **Look and feel:**
- **How it supports the player experience:**
- **Reference / concept art** (links or images in `docs/references/`):
- **Art needs the kit does not cover** (new tiles, objects, avatar parts; these would be added to pixel-kit, not this repo):
- **Audio and music style:**

## 8. Game World Fiction

*Briefly describe the game world and any narrative in player-relevant terms (as presented to the player).*

- **The world:**
- **Narrative premise** (what the player is told or shown):
- **Key characters or places:**

## 9. Platform(s), Technology, and Scope (brief)

*PC or mobile? Tablet or phone? 2D or 3D? Unity or JavaScript? How long to make, and how big a team? How long to first-playable? How long to complete the game? Major risks?*

- **Platform(s):** Web browser (TypeScript, canvas, built with pnpm and Vite) unless you need otherwise. Say so if you do.
- **Input** (keyboard, touch, gamepad):
- **2D / 3D:** 2D pixel art (Pixel Kit)
- **Team size and roles:**
- **Time to first-playable:**
- **Time to complete game:**
- **Major risks:**

## 10. Core Loops

*How do game objects and the player's actions form loops? Why is this engaging? How does this support player goals? What emergent results do you expect or hope to see? If F2P, where are the monetization points?*

- **Moment-to-moment loop** (seconds):
- **Session loop** (minutes):
- **Long-term loop** (hours or days):
- **Why it is engaging:**
- **Emergent results you hope for:**
- **Monetization points** (if any; otherwise "none"):

## 11. Objectives and Progression

*How does the player move through the game, literally and figuratively, from tutorial to end? What are their short-term and long-term goals (explicit or implicit)? How do these support the game concept, style, and player fantasy?*

- **Tutorial / first five minutes:**
- **Short-term goals:**
- **Long-term goals:**
- **How the player moves through the world** (maps, doors, unlocks):
- **Ending / completion:**

## 12. Game Systems

*What systems are needed to make this game? Which ones are internal (simulation, etc.) and which does the player interact with?*

| System | Internal or player-facing? | Notes |
|---|---|---|
| | | |
| | | |
| | | |

*Pixel Kit already provides: game loop, input, camera, walking, doors, scenes. Mark anything you need beyond those.*

## 13. Interactivity

*How are different kinds of interactivity used (Action/Feedback, Short-term Cognitive, Long-term Cognitive, Emotional, Social, Cultural)? What is the player doing moment by moment? How does the player move through the world? How do physics, combat, etc. work? A clear, professional-looking sketch of the primary game UX is helpful.*

| Kind | How it shows up in this game |
|---|---|
| Action / Feedback | |
| Short-term cognitive | |
| Long-term cognitive | |
| Emotional | |
| Social | |
| Cultural | |

- **Moment-by-moment play:**
- **Movement through the world:**
- **Physics / combat / other rules:**
- **Primary UX sketch** (image in `docs/references/`):

---

## Guardrails from the project

These apply to every concept and are not up for negotiation without a conversation:

- **Constrained customization only.** Fixed masks and palettes; no user-supplied art, images or code.
- **Safe gestures only.** Non-contact (wave, sparkle, tip a hat). Nothing contact-based or sexualizable.
- **Credits.** The game must carry: *Pixel art from pixel-sprites by RAGTECH PTE. LTD., licensed under CC BY 4.0.*
