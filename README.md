# PTL · Piece To Look

**Talk through a look. Make it yours on the canvas.**

PTL is a mobile AI stylist that connects a styling conversation with visual outfit creation. Instead of ending with a text recommendation, the development experience lets you compare looks, choose a direction, edit individual clothing pieces on a canvas, and save the result.

[Product introduction](https://ockkk.github.io/ptl-showcase/) · [18-second overview](https://ockkk.github.io/ptl-showcase/preview.webm) · [Developer](https://github.com/ockkk)

> Active development. This showcase was rewritten around the **dev branch reviewed December 7, 2026**, not the older community/OOTD landing page. Application source remains private.

## 1. Start with a conversation

Describe what you want to wear or what feels wrong about an outfit. The stylist conversation presents visual look results alongside its reply. You can compare alternatives and select the look that the next request should refer to.

<img src="chat-comparison.png" alt="PTL dev chat: two outfit options side by side with styling notes and edit controls" width="360" />

In this committed development capture, the user says an outfit feels too much like workwear for meeting a friend. Two options appear with styling notes, bookmark controls, and a **코디 수정** (edit outfit) action. This is development evidence, not a production-quality guarantee.

## 2. Pick a look and keep refining

A selected look becomes the direction for the next turn, instead of treating every message as a fresh styling request. The conversation includes controls for another combination, editing an outfit, and saving it to the lookbook.

<img src="chat-selected.png" alt="PTL dev chat: second outfit selected as the look to continue editing" width="360" />

The second committed capture shows **2안 · 이어서 고치는 룩**, marking option two as the look being continued.

## 3. Open the canvas and make it yours

The canvas is an implemented part of the dev workflow, not just a roadmap idea. A look from chat can be opened for hands-on editing and saved directly from the chat canvas.

### Shape the outfit

- Move individual clothing pieces around the canvas.
- Adjust scale and rotation.
- Change front/back layer order, flip, lock, duplicate, replace, or remove a piece.
- Undo and redo canvas changes.

### Add the missing piece

- Choose items from the wardrobe.
- Add a product link, select a photo, or capture one with the camera.
- Bring products discovered in the conversation into the canvas tray.

**Visual evidence boundary:** Recent chat captures are available above. A matching recent canvas screenshot/live recording was not available for this refresh. Canvas capabilities were checked against the dev mobile implementation; no fabricated canvas screenshot is presented.

## The product loop

**Styling request → visual alternatives → select a look → edit on canvas → save and continue.**

The goal is a useful back-and-forth between conversation and direct manipulation, with the user's clothing pieces at the center—not text advice disconnected from an editable outfit.

## Engineering focus

- **Mobile:** React Native, Expo, and TypeScript.
- **API and data:** NestJS, Fastify, PostgreSQL, and Prisma.
- **Shared contracts:** mobile/API schemas and types in a pnpm workspace.
- Current work includes conversational context, revisions, preference handling, and regression testing of styling behavior.

Source inspection establishes the UI and code paths described here. It does not by itself establish live API success, persistence, or production readiness.

## Why evaluate Grok

I would like to evaluate Grok for contextual styling dialogue, clothing-image understanding, and coding/testing workflows around this chat-to-canvas experience. This is a proposed evaluation direction, not a claim of an existing Grok integration, endorsement, or program acceptance.

## Media and availability

The two images are committed iOS development captures from the dev branch's outfit-comparison work, committed December 4, 2026. The overview video combines these captures with a source-reviewed canvas summary; it is **not a live interaction recording**. See [media provenance](MEDIA.md).

PTL is still under development. This showcase is not a public app release and contains no application source, credentials, backend addresses, or deployment configuration.

Built by [Jongock Hwang / @ockkk](https://github.com/ockkk).
