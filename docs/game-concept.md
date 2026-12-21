# Game Concept: Project Tail Wags

> **How to use this template.** The game stakeholder fills in each section. It is a high-level concept, not a full design: short answers are better than long ones, and "TBD" is an acceptable answer if you add what you need to find out. The italic prompts under each heading are there to guide you. Delete them as you go if you like.
>
> This document is the input to the detailed Game Design Document (GDD), which will be written in `docs/` once this is complete.

> **Review note.** Text marked **Proposed:** is a suggestion for the stakeholder to accept, edit or delete. Unmarked text is the stakeholder's own. Proposals do not change the stakeholder's answers.

| | |
|---|---|
| **Stakeholder** | Dorcas |
| **Date** | 20 Dec 2026 |
| **Status** | In review |

---

## 1. Working Title

*Your game's title should communicate the gameplay and the style of the game.*

In their PAWfect world - where doggie dreams come true (Casual game style)

## 2. Concept Statement

*The game in a tweet: one or two sentences at most that say what the game is and why it's fun.*

Step into the paws of a dog and discover what your PAWfect world would truly be! 
Through daily interactions with people, the environment and other pets, you'll express your feelings, and learn
what makes you feel healthy, happy and safe. 

## 3. Genre(s)

*A single genre is clearer but often less interesting. Genre combinations can be risky. Beware of "tired" genres.*

- **Primary genre:** Animal Life Simulation
- **Secondary genre (optional):** Edutainment
- **Why this choice:** Player experience life from dog's POV (in 3rd person perspective), while understanding canine welfare, body language and commonly misunderstood behaviours by experiencing how everyday situations and human actions can affect a dog's physical and emotional well-being

## 4. Target Audience

*Motivations and relevant interests; potentially age, gender, etc.; and the desired ESRB rating for the game.*

- **Who they are:** kids (>9years), adults considering to have a dog
- **What motivates them:** interest in dogs, dogs' welfare, empathy
- **Related interests / games they already play:** stardew valley, it takes two, tamatgotchi
- **Age range:** 9-40years
- **Desired ESRB rating:** TBD
- **Proposed: primary audience.** Pick one to design for first: kids 9+ (learning through play) or adults considering a dog (reflection). The other becomes a secondary audience. "It Takes Two" is co-op: is multiplayer intended, or is it a single-player reference?
- **Proposed: rating target.** Aim for ESRB E or E10+: gentle tone, no gore or injury, and fear, anger and sadness always followed by a recovery path.

## 5. Unique Selling Points

*Critically important. What makes your game stand out? How is it different from all other games?*

1. Teaches about dogs' welfare and behaviour (science backed)
2. to trigger reflection and inspire change
3.

- **Proposed:** replace or extend the list with differentiators rather than outcomes:
  1. *Play as the dog, not the owner.* Players are the one being misread.
  2. *Learn to read body language by living it.* The dog's ears, tail and posture are the feedback, not a quiz.
  3. *Every scenario ends with a short "what happened and why" recap, with a source,* so the science is visible.

## 6. Player Experience and Game POV

*Who is the player? What is the setting? What is the fantasy the game grants the player? What emotions do you want the player to feel? What keeps the player engaged for the duration of their play?*

- **Who the player is:** a dog of their choice (with preset character i.e. shy, outgoing, active etc)
- **Point of view** (top-down, side-on, first-person, etc.): 3rd-person, with ability to see expressions/behaviours
- **Setting:** tnd
- **Player fantasy:** tbd
- **Target emotions:** fear, anger, uncertainty, happiness, satisfied, and sadness
- **What keeps them playing:** tbd

**Proposed:**
- **Setting:** a dog who moves between a rural home and a city, giving two contrasting welfare environments (links to the "country and city" idea in section 7).
- **Player fantasy:** being understood. The player earns trust by getting people and dogs to read the dog's signals correctly.
- **What keeps them playing:** new places and scenarios unlocked by quests, a "behaviour journal" that fills in as cues are discovered, and the day-by-day state of the dog's five welfare domains.
- **Tone:** gentle and casual. Fear, anger and sadness are shown through the dog's body language and always have a recovery path.

## 7. Visual and Audio Style

*What is the "look and feel" of the game? How does this support the desired player experience? What concept art or reference art can you show to give the feel of the game?*

**Art foundation.** The game is built on [ragTech Pixel Kit](https://github.com/ragTechDev/pixel-kit): `@ragtechdev/pixel-sprites` supplies the art (maps, tiles, objects, avatars) and `@ragtechdev/pixel-engine` supplies the runtime. The look is therefore **pixel art within the kit's existing palette and tile set**. Players choose from fixed masks and fixed palettes; no user-supplied art. Guides: <https://ragtechdev.github.io/pixel-kit/#/docs/start>.

- **Look and feel:** mix of country and city exploration
- **How it supports the player experience:** different environments and settings affects dogs too
- **Reference / concept art** (links or images in `docs/references/`):
- **Art needs the kit does not cover** (new tiles, objects, avatar parts; these would be added to pixel-kit, not this repo):
- **Proposed: art to check first.** Confirm whether `pixel-sprites` has dog or other animal avatars and enough animation frames for body language (ears, tail, posture, play bow, lunge). If not, list them here as pixel-kit additions. Also add a few reference images to `docs/references/`.
- **Audio and music style:** light and casual 

## 8. Game World Fiction

*Briefly describe the game world and any narrative in player-relevant terms (as presented to the player).*

- **The world:** tbd
- **Narrative premise** (what the player is told or shown): tbd
- **Key characters or places:** tbd

**Proposed:**
- **Narrative premise:** the player's dog starts in one home and later lives in another, in a different environment. Each place shows how people, space and routine affect the dog's wellbeing.
- **Key characters:** an owner, a child, a neighbour or stranger, and two or three other pets with different temperaments (for example shy, boisterous, protective).
- **Key places:** a rural home and its surroundings, a city flat, a park, and a vet. Each place maps to doors and unlocks.

## 9. Platform(s), Technology, and Scope (brief)

*PC or mobile? Tablet or phone? 2D or 3D? Unity or JavaScript? How long to make, and how big a team? How long to first-playable? How long to complete the game? Major risks?*

- **Platform(s):** Web browser (TypeScript, canvas, built with pnpm and Vite) unless you need otherwise. Say so if you do.
- **Input** (keyboard, touch, gamepad): keyboard, touchpad
- **2D / 3D:** 2D pixel art (Pixel Kit)
- **Team size and roles:** tbd
- **Time to first-playable:** 1-2 months?
- **Time to complete game:** tbd
- **Major risks:** tbd

**Proposed risks:**
- Dog and body-language animation may need new art in pixel-kit.
- Scientific accuracy: name the framework (the Five Domains model) and a vet or behaviourist advisor to review content.
- Scope creep from covering both country and city.
- **Suggested first-playable (vertical slice):** one place, one scenario, one dog, one visible welfare meter.

## 10. Core Loops

*How do game objects and the player's actions form loops? Why is this engaging? How does this support player goals? What emergent results do you expect or hope to see? If F2P, where are the monetization points?*

- **Moment-to-moment loop** (seconds):
- **Session loop** (minutes):
- **Long-term loop** (hours or days):
- **Why it is engaging:**
- **Emergent results you hope for:**
- **Monetization points** (if any; otherwise "none"):

**Proposed:**
- **Moment-to-moment loop:** move, sniff, and respond to a person, dog or object with a bark, wag or play bow. The dog's body language changes in response.
- **Session loop:** a scenario (for example a child runs up, or a loud truck passes) where the player's choices change the outcome, ending with a short "what happened and why" recap.
- **Long-term loop:** a day cycle where the five welfare domains (nutrition, environment, health, behaviour, mental state) rise and fall. Completed quests unlock places and fill the behaviour journal.
- **Why it is engaging:** the player learns by being misread and then getting understood, not by answering questions.
- **Emergent results you hope for:** players start noticing real dogs' signals and approach them differently.
- **Monetization points:** none.

## 11. Objectives and Progression

*How does the player move through the game, literally and figuratively, from tutorial to end? What are their short-term and long-term goals (explicit or implicit)? How do these support the game concept, style, and player fantasy?*

- **Tutorial / first five minutes:** demo of movement keys, option to bark, wag tail and play bow. Can fast run, jump and lunge. 
- **Short-term goals:** Understand the needs of a dog (5 domains), and typical behaviours when dogs meet humans/other dogs.
- **Long-term goals:** Knowledge of subtle dog behavioural cues that otherwise might have been missed, and how people should approach dogs
- **How the player moves through the world** (maps, doors, unlocks):doors and unlocks with some quests.
- **Ending / completion:** tbd

**Proposed ending:** the player reaches a "PAWfect world" state, with high welfare across all five domains and a complete behaviour journal, followed by a short reflection screen.

## 12. Game Systems

*What systems are needed to make this game? Which ones are internal (simulation, etc.) and which does the player interact with?*

| System | Internal or player-facing? | Notes |
|---|---|---|
| **Proposed:** Five-domain welfare meters | Both | Internal state, shown to the player in a simple form. New engineering, not in the kit. |
| **Proposed:** Emotion and body-language state | Both | Drives the dog's visible ears, tail and posture. Needs animation art. |
| **Proposed:** Scenario and quest scripting | Internal | Triggers events, tracks choices and unlocks doors. |
| **Proposed:** Dialogue and recap screens | Player-facing | Short "what happened and why" text with a source. |
| **Proposed:** Behaviour journal | Player-facing | Fills in as cues are discovered. Saved between sessions. |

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

- **Moment-by-moment play:** tbd
- **Movement through the world:** tbd
- **Physics / combat / other rules:** tbd
- **Primary UX sketch** (image in `docs/references/`): tbd

**Proposed:**
- **Action / Feedback:** the dog's body language changes immediately when the player barks, wags or play-bows.
- **Short-term cognitive:** read a person's or dog's signals and pick a response.
- **Long-term cognitive:** learn the five domains and recognise cues across scenarios.
- **Emotional:** empathy, from being misread and then understood.
- **Social:** interactions with people and other pets of different temperaments.
- **Cultural:** how people treat and approach dogs.

---

## Open questions for the stakeholder

- **Lunge and contact.** The tutorial includes a lunge, and the game has interactions with people and other dogs. The guardrails allow non-contact gestures only. How should a lunge or any physical interaction be shown? One option: an animation that stops short of contact, with the dog's discomfort shown rather than any harm.
- **Tone.** Fear, anger and sadness are target emotions, but the audience starts at 9 and the audio is "light and casual". Is the proposed approach (gentle tone, always a recovery path) acceptable?

## Guardrails from the project

These apply to every concept and are not up for negotiation without a conversation:

- **Constrained customization only.** Fixed masks and palettes; no user-supplied art, images or code.
- **Safe gestures only.** Non-contact (wave, sparkle, tip a hat). Nothing contact-based or sexualizable.
- **Credits.** The game must carry: *Pixel art from pixel-sprites by RAGTECH PTE. LTD., licensed under CC BY 4.0.*

