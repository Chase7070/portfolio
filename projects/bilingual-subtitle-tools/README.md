# Bilingual Subtitle Tools — macOS & iOS

**Personal tools for understanding spoken English and keeping useful language notes.**

[Back to portfolio](../../README.md)

**Personal project series · Active development · Both source repositories are private and not publicly available**

Portfolio snapshot: **30 November 2026**.

This series grew from a practical listening need: follow spoken English with Chinese support, revisit earlier sentences, and retain useful language for later study. I developed two native applications around that need, adapting audio capture, subtitle presentation, and session handling to each platform.

| Application | Platform | Main use |
| --- | --- | --- |
| **VoiceSubtitleMVP** | macOS | Listen to system audio or a microphone, view bilingual subtitles, and export learning notes |
| **CinemaSubtitle** | iPhone | Listen through the microphone, read English and Chinese subtitles, and revisit local listening history |

The applications share a problem domain and similar engineering concerns. They are independent projects with platform-specific implementations, rather than a single shared codebase or a synchronized cross-device service.

## My contribution

Both are entirely personal projects. As project owner and developer, I work on the Swift interfaces, audio capture, speech and translation integration, session lifecycle, local storage, and regression checks.

The speech recognition and translation models are provided by Apple. My work focuses on turning their asynchronous results into usable application behaviour: revisable transcripts, correctly paired translations, readable subtitles, and recoverable learning records.

## macOS — VoiceSubtitleMVP

### From desktop audio to learning notes

The Mac application supports **System Audio**, **Microphone**, and an explicitly labelled **Mock** demonstration mode. System audio capture uses a Core Audio Process Tap and a private aggregate device, without creating a screen-capture session or changing the default output device.

The main window shows the session's English transcript and a sentence-based bilingual history. Users can revisit earlier sentences without new results pulling them back to the bottom, then return to the latest subtitle when ready.

- A subtitle overlay presents English and Chinese while another application is in use.
- Menu-bar and application-menu controls manage recognition, pause/resume, and overlay visibility.
- Overlay controls adjust position, width, language-specific font sizes, and background opacity; locking enables click-through behaviour.
- Sentence bookmarks save useful language without stopping recognition.
- Completed sessions export to Markdown, keeping each English sentence beside its Chinese translation and marking unfinished fragments separately.

The main window, overlay, and menu bar share one recognition session. Closing the main window or hiding the overlay does not itself end translation or create another capture session.

### Engineering highlights

**Revision-aware transcription.** Recognition results can change as more audio arrives. The application replaces results by audio time range, combines adjacent segments, and applies sentence-boundary rules instead of treating every partial result or pause as a new sentence.

**Translation consistency.** A translation for an older sentence revision must not overwrite the current text. Display, history, and export use the same sentence data, while stale translation results are rejected.

**Session and save lifecycle.** Pause stops new audio input while allowing pending work to finish; resume continues the same session. Save cancellation and write failures retain pending content. Quit handling coordinates capture shutdown, translation completion, and the user's save decision.

**Native window integration.** SwiftUI provides the application interface, while an AppKit panel supports the floating, non-activating subtitle surface. Window visibility, click-through state, and recognition state are managed separately.

## iPhone — CinemaSubtitle

### A portable listening companion

CinemaSubtitle uses the iPhone microphone to hear English speech and displays English alongside Simplified Chinese. A typical test setup is a computer or television playing dialogue through its speakers while the phone listens nearby.

- Start and Stop control the listening session, with English drafts appearing before confirmed segments are translated.
- Independent English and Chinese font controls and adjustable brightness support comfortable reading.
- Subtitle history follows new text when appropriate and preserves the reading position when browsing earlier lines.
- Confirmed bilingual text and timestamps are saved locally as listening sessions; audio recordings are not saved.
- A Live Activity implementation provides a lock-screen subtitle card with paging and a return-to-latest action.

This app uses microphone input. It does **not** capture another iPhone app's internal audio, and cannot directly hear audio routed only through headphones. Playback coexistence and speaker-based use depend on the source app, audio route, and real-device conditions.

### Engineering highlights

**Streaming subtitle state.** Draft and confirmed recognition results are handled separately, with protections against duplicate callbacks and obsolete translations.

**Reading continuity.** Automatic following and manual history browsing have different behaviours so incoming subtitles do not interrupt a user reading an earlier sentence.

**Local persistence.** Listening history stores confirmed text and timestamps for later reading and deletion, without retaining the original audio.

**Display and lifecycle handling.** Brightness restoration, audio interruptions, foreground/background transitions, and lock-screen presentation require coordination beyond the recognition request itself. Background listening and the Live Activity are implemented, but full lock-screen recognition-and-translation validation on a physical device remains pending.

## Technology

| Area | macOS | iPhone |
| --- | --- | --- |
| Interface | Swift, SwiftUI, AppKit | Swift, SwiftUI |
| Audio | Core Audio Process Tap, AVFoundation, microphone capture | AVFoundation microphone capture and audio-session handling |
| Speech | Apple SpeechAnalyzer / SpeechTranscriber | Apple SpeechAnalyzer / SpeechTranscriber |
| Translation | Apple Translation with an application-owned session | Apple Translation integrated with subtitle processing |
| Platform integration | Menu bar, subtitle panel, save dialogs, quit coordination | ActivityKit and lock-screen Live Activity extension |
| Learning records | Sentence bookmarks and Markdown session export | Local bilingual listening history |

The current projects target **macOS 26+** and **iOS 26+**, respectively, on hardware supporting SpeechTranscriber. Model preparation may require network access and system-managed downloads. The implementations use Apple's device-side capabilities rather than a custom hosted transcription service.

## Validation status and limits

This case study is based on the current source and project documentation. Preparing the portfolio did not rerun builds, regression checks, or real-audio tests.

**macOS:** the project contains regression checks for transcript revisions, sentence segmentation, stale translation rejection, save/export behaviour, session transitions, and overlay state. Those checks do not establish real microphone/system-audio performance, window behaviour in every full-screen environment, or compatibility with protected streaming media. Missing translation resources produce a labelled fallback state rather than a claim of successful translation.

**iPhone:** the project records earlier simulator/device-target builds and subtitle-state checks. A maintainer report dated 26 November 2026 describes offline use on an iPhone 15 Pro Max running iOS 26.2.1; this is single-device feedback, not broad offline certification. Lock-screen end-to-end behaviour and long-session stability still need device testing. A known issue can leave the first sentence after a quiet period untranslated while subsequent sentences recover.

Neither application claims fixed latency, guaranteed recognition accuracy, universal media compatibility, or a completed public release. Mock/demo content is kept distinct from real recognition and translation results.

## Screenshots

Application screenshots will be added in a future update. This text-only edition includes no simulated interface images or empty image links.

Planned views include the Mac transcript/history window, subtitle overlay and exported notes, plus the iPhone subtitle view and listening history. A lock-screen example will be included once its real-device behaviour has been confirmed.

## Availability and continuing development

**Both source repositories remain private and are not publicly available.** This portfolio describes the projects without distributing code, private learning notes, or installation credentials.

Work continues on recognition and translation reliability, audio interruptions, long-session behaviour, and platform-specific usability. Future updates will distinguish implemented features from device-verified behaviour and planned work.

[Back to portfolio](../../README.md)
