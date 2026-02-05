# Specification

## Summary
**Goal:** Build a multi-language (English/Tamil/Hindi) Indian Sign Language translation and learning web app with accessible UI, webcam-based sign recognition baseline, voice I/O, a recorder, a gesture library, and beginner books backed by a Motoko canister.

**Planned changes:**
- Add three top-level routes: Landing (intro, language selector, CTAs), Login/Guest (Internet Identity + guest), and Home dashboard (persistent navbar + module cards).
- Implement global UI/content localization (English/Tamil/Hindi) via structured translation resources and a dropdown that updates instantly.
- Build Sign Language → Text & Voice module: webcam start/stop, status indicators, ML-ready pipeline separation (landmarks → features → classifier), rolling history, and safe handling of unsupported labels.
- Add browser text-to-speech with Speech ON/OFF and output language selection with graceful voice fallback.
- Build Voice → Text & Translation module: mic start/stop, speech-to-text display, offline dictionary/phrase mapping translation among English/Tamil/Hindi, and clear unknown-word behavior.
- Build Recorder module: record webcam video and microphone audio, store in-session locally, list recordings (timestamped), and provide playback with conflict prevention.
- Build Teaching/Learning module: lesson flows (alphabets/numbers/words), practice mode using the recognition pipeline for feedback, and progress tracking (persist for signed-in; session/optional local storage for guests).
- Build Gesture Library module: backend-served gesture metadata with visuals, multilingual meanings, search, and filters (category + meaning language), with client-side caching.
- Build “Basic Language Books” module: three child-friendly books (English/Tamil/Hindi) with curated sample content served from backend data structures and UI-language-aware headings/labels.
- Add Accessibility & Settings panel: dark mode, high contrast, large text, Speech ON/OFF, and camera/microphone enable/disable that modules respect, with persistence (signed-in or local storage).
- Implement Motoko single-actor backend API to fetch gestures (with optional filters/search), fetch books/lessons, and save/restore user progress using language-extensible data fields.
- Apply a modern, colorful, child-friendly responsive theme (blue/purple/green/white) with lightweight animations and an intentional dark mode variant.
- Add beginner-friendly repo documentation: architecture overview (React frontend + Motoko backend), setup/run steps, module guide, and notes on extending gestures/languages/classifier.
- Add and wire generated static images under `frontend/public/assets/generated` for landing, dashboard, and module headers/cards with responsive sizing and accessible alt text.

**User-visible outcome:** Users can navigate a themed, accessible app in English/Tamil/Hindi; sign in or continue as guest; translate signs via webcam with optional speech output; speak to transcribe and offline-translate across the three languages; record and replay video/audio; learn ISL with guided lessons and practice feedback with tracked progress; browse/search a multilingual gesture library; and read beginner-friendly language books.
