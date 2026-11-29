# AI Image Generator — Android App & Security Hardening

**A Kotlin client that turns text prompts into images, with a hardened release workflow.**

[Portfolio](../../README.md) · [GitHub repository](https://github.com/Chase7070/compsci702-re-project-chase) · [Technical documentation](https://github.com/Chase7070/compsci702-re-project-chase#readme)

This COMPSCI 702 project combines Android development, API integration, and security engineering. The app authenticates with an external course AI service, submits a prompt, previews the result, and saves images to the device gallery.

<table>
  <tr>
    <td align="center" valign="top"><img src="images/car-generation.jpg" width="280" alt="Android app showing a vehicle generated from a text prompt"><br><strong>Vehicle image generation</strong></td>
    <td align="center" valign="top"><img src="images/cat-generation.jpg" width="280" alt="Android app showing a generated cat image"><br><strong>Animal image generation</strong></td>
  </tr>
</table>

*Development screenshots from the source repository, showing prompt entry, image preview, and Generate/Save controls.*

## My contribution

From the Build phase onward, I independently implemented the Kotlin Android client and its documented build and security work:

- Built authentication, prompt submission, image preview, and gallery saving.
- Implemented validation, loading feedback, cancellation, and error handling.
- Structured the app into UI/ViewModel, use-case, repository, and networking layers.
- Implemented release obfuscation, credential handling, network protection, and runtime checks.
- Documented architecture, build behaviour, and security tradeoffs.

This contribution scope covers the client represented in the repository, not unrelated course-team deliverables or the external AI model and backend.

## From prompt to saved image

```text
Activity + ViewBinding → ViewModel + StateFlow → Use case → Repository
                                                              ↓
                                                       Retrofit / OkHttp
                                                              ↓
                                                        Course AI API

Validated image URL → Coil preview / MediaStore gallery save
```

The client obtains a signature through `/auth`, then submits it with the prompt to `/generate_image`. Returned image paths are normalized and validated. Authentication, generation, and image-loading failures produce distinct feedback.

Coroutines handle asynchronous work and cancellation; StateFlow exposes loading, success, and error states. API requests, Coil previews, and gallery downloads share a configured OkHttp client so image saving follows the same network policy.

## Security engineering

| Concern | Implemented controls |
| --- | --- |
| Static analysis | R8/ProGuard, resource shrinking, StringFog string obfuscation |
| Bootstrap credentials | Build-time AES-GCM encryption and generated fragments, with derivation tied to app and signing information |
| Network access | HTTPS, release certificate pinning, host allowlisting, image URL and content-type validation |
| Storage and logging | Keystore-backed encrypted preferences, disabled backup, redacted credential-bearing DTOs, debug-only OkHttp logging |
| Runtime integrity | Signing verification and debugger/hooking checks guarding sensitive operations |

Release protection is balanced with correctness: Gson keep rules preserve response parsing, and development builds allow proxy debugging while release builds enforce network and integrity policies. Session upgrade and refresh behaviour depend on service support, with a bootstrap fallback where needed.

**Security boundary:** these controls increase reverse-engineering effort. They cannot make reusable client-side credentials impossible to recover, because the app still needs plaintext material at runtime.

## Technology and environment

- **UI:** Kotlin, XML layouts, ViewBinding, Material Components.
- **State and networking:** ViewModel, StateFlow, coroutines, Retrofit, OkHttp, Gson.
- **Images:** Coil and Android MediaStore.
- **Build:** Kotlin 1.9.24, Gradle Kotlin DSL, JVM target 17; Android minimum API 24 and compile/target API 34.

Generation requires valid credentials and availability of the external course service. The repository contains the Android client, not a hosted generation service or model. See the [source README](https://github.com/Chase7070/compsci702-re-project-chase#readme) for implementation details.

**Image source:** `docs/images/car-generation.jpg` and `docs/images/cat-generation.jpg` in the public repository, copied here without alteration.

[Back to portfolio](../../README.md)
