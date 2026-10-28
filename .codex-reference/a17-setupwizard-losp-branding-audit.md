# Android 17 LOSP Setup Wizard branding audit

**Audit date:** 2026-10-28  
**Scope:** read-only review of the available Android 17 source repositories, with `/home/BUILDS/@android/cr-LOSP` used as the requested Android 16 reference. No source files were changed and no build was run.

## Executive findings

- The available Android 17 checkout is a collection of repository worktrees, not a complete product checkout. It contains the Lineage Setup Wizard repository and some shared LOSP repositories, but not `device/google/blazer`, `vendor/lineage`, `vendor/pixel-style`, the actual GMS prebuilts, or `out/target/product/blazer`. As a result, the A17 blazer package inclusion graph and runtime overlay enablement cannot be proven from this workspace. The report distinguishes evidence from expected A16-derived behavior.
- The A17 app source builds the module **`LineageSetupWizard`**, package **`org.lineageos.setupwizard`**. Its project-owned flow includes the welcome, restore, location, Lineage feature, device setting, and completion screens. Its default English strings still identify the OS as LineageOS, name Lineage Recovery and LineageOS features, and link to Lineage’s privacy page. These are the most direct branding issues to address in the A17 source.
- Android 16’s blazer GMS configuration includes the ROM wizard alongside Google’s `SetupWizardPrebuilt_versioned` and `SetupWizardPixelPrebuilt_versioned`; the Pixel expressive RRO targets `com.google.android.pixel.setupwizard`. The A16 expressive overlay already supplies LOSP wording for the Google/Pixel wizard while retaining Google/Pixel-specific retail demo IDs, URLs, fonts and functionality. This is the right conceptual split to preserve in A17, provided the A17 product config still includes the same modules.
- A16’s Pixel expressive overlay contains four LOSP strings: `bc_welcome_message`, `deferred_setup_wizard_title`, `device_name`, `setup_wizard_title`. The A17 workspace does not contain that overlay or its A17 equivalent, so whether these values have been ported, renamed, or are now upstream defaults is unresolved.
- The Lineage wizard’s `drawable/logo.xml` is visibly referenced by welcome/completion and Lineage services UI; it is a Lineage glyph, not neutral AOSP or Google branding. Replace this ROM-owned artwork with LOSP artwork. There is no evidence in the checked A17 app resources of crDroid or Evolution X artwork.
- Preserve Google/Pixel’s Material 3 Expressive layouts, animation, font choices, provisioning flow and dynamic color. If a restrained LOSP accent is desired, apply it only to a ROM-owned wizard surface and only after checking how it interacts with Material/Monet; avoid replacing Pixel’s expressive illustration set or forcing recovery’s `#10C8C8` / `#007A7A` into Google-owned screens.

## Evidence boundary and method

The Android 17 repository root `/home/BUILDS/repos/LOSP-17.0` contains individual source worktrees such as `SetupWizard`, `base`, `build`, `lineage`, and `gms`. It does **not** contain product/device/vendor repositories for blazer in this checkout. No A17 product makefiles, vendor overlay manifests, Google prebuilt package definitions for the actual product, or built APKs were found. Therefore, inclusion statements below marked **A16 reference** are not claims that the A17 blazer product has already been built or configured identically.

The app tree was examined at `SetupWizard/app`; relevant local evidence includes `app/Android.bp`, the main `values/strings.xml`, `values/colors.xml`, `values/config_partner.xml`, `drawable/logo.xml`, layouts, scripts, and Kotlin references to resources. The A16 reference was traced through `vendor/lineage/config/common.mk`, `gms_full.mk`, `pixel.mk`, and the Pixel expressive overlay under `vendor/pixel-style`.

## Setup Wizard component map

| Component | Source path / module | Role | A17 blazer inclusion status |
|---|---|---|---|
| Lineage Setup Wizard | A17: `SetupWizard/app`; module `LineageSetupWizard`; package `org.lineageos.setupwizard` | ROM-owned flow and UI: welcome, locale, setup sequence, restore handoff, location/privacy choices, Lineage services and completion | Source is present. Product inclusion for blazer is **not verifiable** without A17 device/product makefiles. A16 `vendor/lineage/config/common.mk` adds `LineageSetupWizard` for non-automotive products. |
| Google SetupWizard | A16 package/module `SetupWizardPrebuilt_versioned`; package `com.google.android.setupwizard` | Google-owned setup/provisioning functionality and screens; GMS integration | A16 `vendor/lineage/config/gms_full.mk` includes it under GMS. A17 inclusion not verifiable locally. |
| Pixel SetupWizard | A16 package/module `SetupWizardPixelPrebuilt_versioned`; package `com.google.android.pixel.setupwizard` | Google/Pixel augmentation, Pixel setup content and expressive flow | A16 GMS product config includes it. A17 inclusion not verifiable locally. |
| Pixel expressive Setup Wizard overlay | A16 `vendor/pixel-style/rro_overlays/PixelSetupWizardOverlayExpressive`; module `PixelSetupWizardOverlayExpressive`; overlay package `com.google.android.pixel.setupwizard.overlay.expressive`; target `com.google.android.pixel.setupwizard`, target name `PixelSetupWizard` | Pixel/Google UI resources, expressive artwork, arrays, bools, colors, dimensions and selected identity strings | In A16 `vendor/lineage/config/pixel.mk` lists it in `PRODUCT_PACKAGES`; actual blazer artifact exists at `out/target/product/blazer/product/overlay/PixelSetupWizardOverlayExpressive.apk`. A17 equivalent/inclusion not verifiable here. |
| GMS Setup Wizard partner resources | A17 app `SetupWizard/app/src/main/res/values/config_partner.xml` (for the Lineage wizard partner customizations) | Dynamic color and small partner behavior flags for the Lineage wizard; not a GMS overlay APK | Included as resources in Lineage app when built. Its current config enables dynamic and full dynamic color and hides payment action. Do not disable dynamic color as a branding shortcut. |
| Android/AOSP Setup Wizard libraries | AOSP paths in a full source tree include `frameworks/opt/setupwizard` and device/framework integration | UI libraries, provisioning support and shared functionality; not a separate ROM logo source by itself | The local A17 slice lacks the product build graph needed to determine which libraries are linked. A16 manifest includes the framework setupwizard project. |
| AOSP Car Setup Wizard | `frameworks/opt/car/setupwizard` in full source trees | Automotive-specific flow | Irrelevant to normal phone `lineage_blazer` unless the product is automotive; blazer is a phone target. A17 product config unavailable. |
| Device-specific Setup Wizard overlays | Usually device/vendor target-specific RROs or product resources under device/vendor directories | Device behavior/configuration, sometimes setup flags and illustrations | No A17 blazer source directory is present in the workspace, so no such overlay can be confirmed or ruled out. A16 inventory did not expose a blazer-specific Setup Wizard branding overlay. |
| Vendor Lineage Setup Wizard resources | A16 `vendor/lineage/config/{common.mk,gms_full.mk,pixel.mk}` | Package inclusion and Setup Wizard system properties/feature flags | Absent from A17 checkout. A16 reference described below. |
| LOSP-specific Setup Wizard resources | A16 LOSP-modified Pixel expressive strings in the overlay’s `res/values/strings.xml` | LOSP naming in Google/Pixel welcome, deferred setup, device name and title | The A16 overlay shows LOSP values. No corresponding A17 overlay/resource is available locally. |
| Other ROM overlays (crDroid / Evolution X) | No matching A17 source paths found in available repositories | Potential inherited ROM identity | No direct crDroid or Evolution X Setup Wizard strings or artwork were found in the available A17 Lineage SetupWizard resource source. Product/vendor trees are missing, so global exclusion cannot be certified. |

### A16-derived GMS stack (reference, not A17 proof)

The A16 inheritance path visible in the historical tree is:

1. `vendor/lineage/config/common.mk` includes `LineageSetupWizard` in `PRODUCT_PACKAGES` outside automotive builds.
2. `vendor/lineage/config/gms_full.mk` includes `SetupWizardPrebuilt_versioned` and `SetupWizardPixelPrebuilt_versioned` in GMS builds.
3. `vendor/lineage/config/pixel.mk` includes `PixelSetupWizardOverlayExpressive` in `PRODUCT_PACKAGES`, and sets Pixel Setup Wizard properties including `setupwizard.theme=glif_expressive`, `setupwizard.feature.show_pixel_tos=true`, and other Google flow flags.
4. The overlay manifest targets `com.google.android.pixel.setupwizard` / `PixelSetupWizard` and is product-specific. In the A16 built blazer product it appears as `product/overlay/PixelSetupWizardOverlayExpressive.apk`.
5. The A16 `LineageSetupWizard` package remains independently included. It provides the ROM-specific flow and resources. Google Setup Wizard and Pixel Setup Wizard provide Google/Pixel setup functionality and screens; they are not the same package as the Lineage/ROM wizard.

For A17 `WITH_GMS=true`, this is a reasonable working hypothesis only. Verify against A17 `device/google/blazer/*.mk`, `vendor/lineage/config/{common.mk,gms_full.mk,pixel.mk}`, the GMS prebuilts product makefiles, overlay package enablement, and final `product/overlay` artifacts before treating it as confirmed.

## Android 17 user-visible branding inventory

### ROM-owned strings that should be LOSP-branded

The default English resources at `SetupWizard/app/src/main/res/values/strings.xml` contain the following ROM-owned branding and should be changed for an LOSP product build:

| Resource / current value | Classification | Recommendation |
|---|---|---|
| `os_name = LineageOS` | A: user-visible ROM identity; consumed by welcome and Lineage settings code | Set the ROM product name to `LOSP` (or use a product-config override if the project intends a reusable upstream app). |
| `setup_welcome_message = Welcome to {name}` | A: ROM welcome screen | Keep structure; `os_name` makes it say “Welcome to LOSP.” |
| `intro_restore_subtitle` mentions Seedvault backup from `{name}` | A: ROM restore/handoff copy | Keep the sentence and Seedvault attribution; substitute LOSP through `os_name`. |
| `update_recovery_title = Update Lineage Recovery` | A: ROM recovery component identity | Rename to the actual LOSP recovery product name, e.g. “Update LOSP Recovery,” only if that is the shipped recovery name. |
| `update_recovery_description` and `update_recovery_setting` say Lineage Recovery | A: ROM-owned recovery update behavior | Replace “Lineage Recovery” with the actual LOSP recovery name. Keep the behavior explanation unchanged. |
| `setup_services = LineageOS features` | A: ROM-owned settings screen heading | Rename to `LOSP features` or a less branded neutral heading such as `Additional settings`. |
| `services_pp_explanation` names the project privacy policy | A: ROM-owned privacy explanation | Change project placeholder to LOSP and ensure a real LOSP privacy policy exists before linking/claiming one. |
| `services_help_improve_cm` and `services_metrics_label` use project name | A: ROM-owned telemetry consent | Replace with LOSP only if telemetry destination, consent and privacy policy are actually LOSP-owned. Do not imply diagnostics are sent to Lineage. |
| `services_privacy_policy_uri = https://lineageos.org/legal` | A: ROM-owned policy destination | Must point to the LOSP policy or be removed/updated along with the service screen. A brand-only text substitution without changing the destination is incorrect. |

These strings appear in many translated `values-*/strings.xml` files. Many localizations contain translated equivalents of Lineage welcome, Lineage Recovery, LineageOS features, and the Lineage privacy wording. For a complete localized LOSP experience, update the default resources and translation catalog/locales together; otherwise non-English devices will continue to show Lineage branding. The source’s translated strings are not separate product brands; they are inherited translations of these ROM-owned statements.

Navigation labels (“Next”, “Skip”, “Finish”), accessibility labels, locale/device information, network/SIM setup, date/time, generic “your device” wording and the work profile are generic flow copy, not ROM identity. Leave them unchanged. The finish screen text “Swipe up to go home” / equivalent instructions is functional navigation copy, not ROM branding.

### Branding match classification

- **A — genuinely user-visible ROM branding:** default English `os_name`, welcome/restore substitutions via `os_name`, recovery update name, Lineage feature heading, Lineage-specific telemetry/privacy copy and URL, and the Lineage logo drawable. These are the proposed LOSP changes.
- **B — legitimate upstream/Google/Pixel wording:** Pixel overlay Google Sans font resources, Pixel setup/retail demo identifiers, Google URLs, Google/Pixel privacy and terms screens, Google account restore, Pixel expressive UI naming and Google provisioning content. Keep them where supplied by Google/Pixel. A ROM-owned LOSP greeting in the Pixel overlay is appropriate; replacing Google/Pixel legal or functional language is not.
- **C — internal/non-visible:** package/module identifiers (`org.lineageos.setupwizard`, `LineageSetupWizard`), intent actions, script resource names (`lineage_wizard_script*`), Java/Kotlin package names, comments and SPDX attribution. These are not user-visible branding; do not rename during a visual/text audit because of compatibility and maintenance cost.
- **D — obsolete/dead:** no A17 dead branding resource can be asserted without the full product graph. The raw non-Lineage wizard scripts coexist with Lineage scripts; runtime code selects the Lineage script URI, so non-selected raw scripts are candidates for dead-resource classification, not user-visible branding. Verify their references and resource shrinking/build behavior before deleting anything.

The requested case-insensitive search terms find no evidence in the available A17 SetupWizard app English defaults of crDroid, Evolution X, or generic AOSP user-facing brand text. `Android Open Source Project` and `LineageOS Project` occurrences in source headers are copyright/attribution, category C. References to Lineage in package names, actions, class names, and internal script IDs are also category C. `LineageOS` translated strings remain category A when shown as visible copy, but copyright headers are category C.

## Visual resource inventory

- `SetupWizard/app/src/main/res/drawable/logo.xml` draws the Lineage “lineageOS” emblem in `@color/lineage_accent`. It is referenced by the welcome layout and finish layout and by the Lineage settings activity. This is visible Lineage-specific artwork (A), not an AOSP/Google mark. Replace the vector/path with LOSP-owned artwork; retain resource name `logo` to avoid layout/code churn.
- `values/colors.xml` includes `lineage_accent` (`#167C80`) and `finish_swipe_arrow` (`#82D5C7`), plus button and TV colors. The former is a ROM identity accent; the arrow also visually echoes that accent. Both are candidates for a coordinated LOSP treatment. Other setup buttons use Android system primary/on-primary colors; these are tied to system dynamic color/Material and should remain system-driven.
- `values/config_partner.xml` enables `dynamic_color_enabled` and `full_dynamic_color_enabled`. Preserve these settings. Disabling dynamic color to force a fixed ROM palette would degrade Material 3 behavior and may conflict with Pixel theming.
- SetupWizard includes generic feature icons, a wallpaper preview, and Lottie navigation/welcome animations. No crDroid, Evolution X or explicit AOSP logo was found in the available A17 app assets. A full Pixel expressive overlay inventory is unavailable in A17.
- A16 Pixel expressive overlay artwork is Google/Pixel expressive art, including welcome background animations, hand wave, gesture education, deferred setup and loading/closing illustrations. Keep this art as part of the Pixel surface unless LOSP commissions equivalent art and has a clear reason to replace it. The A16 LOSP branding change modified strings, not the Pixel illustration set.

## Pixel Setup Wizard expressive overlay: A16 reference and A17 gap

The A16 equivalent exists at `vendor/pixel-style/rro_overlays/PixelSetupWizardOverlayExpressive`. It is a product-specific RRO, module `PixelSetupWizardOverlayExpressive`, manifest target `com.google.android.pixel.setupwizard`, target name `PixelSetupWizard`, and A16 product package inclusion is in `vendor/lineage/config/pixel.mk`. The A16 blazer output confirms the package was built and copied into the product overlay directory.

Its `res/values/strings.xml` contains LOSP values:

- `bc_welcome_message`: `Welcome to LOSP`
- `deferred_setup_wizard_title`: `Finish setting up LOSP`
- `device_name`: `LOSP`
- `setup_wizard_title`: `LOSP Setup`

This is a suitable semantic port to A17 if the target resource names and overlayable declarations are unchanged. Confirm against A17’s matching Pixel Setup Wizard prebuilt resource table and overlayable policy before copying. Preserve all other A16 overlay strings, including Google retail demo component/download/checksum values, launcher handoff intents and Google Sans font-family choices; those are Google/Pixel integration details, not ROM branding. Do not change package names or target package.

A16 repository history identifies commit `2389141` (`pixel-style: Drop unused overlay implementations`) as the commit containing the current expressive overlay string file. Its diff is a broad overlay import/cleanup and does not, by subject alone, establish the original LOSP branding commit. The checked history did not reveal an isolated dedicated branding commit. The current file is committed in the A16 reference tree and its four LOSP strings are visible in `git blame` at that commit.

## Android 16 comparison and A17-specific considerations

- A16 LOSP branding in the Pixel expressive overlay is already implemented as four resource overrides. Preserve that semantic behavior in the A17 overlay, adapting only when A17 resource names or overlayable restrictions differ.
- The A17 Lineage wizard source still has `os_name=LineageOS`, Lineage Recovery/feature labels and Lineage privacy/telemetry copy in English. These values are not made LOSP merely because the ROM itself is LOSP; they require a product-level override or source customization.
- The A17 source in this workspace is branch `lineage-24.0` and the SetupWizard app uses Gradle/Kotlin build files and current resource layout. A16’s Pixel overlay is the only inspected overlay source with explicit LOSP wording. No A17 Pixel overlay directory is present to compare resource-by-resource.
- Pixel expressive setup is feature/property-driven. A16 enables a `glif_expressive` theme and many feature flags via product properties. Those settings control Google/Pixel setup flow/provisioning and should not be blindly cherry-picked or altered as visual branding. Revalidate property names, target resources and flags against A17 sources/prebuilts.
- Android 17 can change Pixel prebuilt versions, RRO overlayable allowlists, target resource names, theme behavior, provisioning steps and completion/launcher handoff. Therefore, the A16 four-string overlay is a semantic porting reference, not a safe direct cherry-pick. The current workspace lacks the Android 17 Pixel prebuilt and overlay directories required to audit exact deltas.
- No product-config diff or A17 build history for blazer could be inspected because its device/vendor worktrees are not present. Do not claim A17’s runtime flow or modules based solely on directory names.

## Recommended LOSP change scope

### 1. Product branding in the Lineage/ROM wizard

Preferred implementation is a LOSP product resource overlay targeting `org.lineageos.setupwizard`, if the A17 tree has a suitable project-owned overlay mechanism. This keeps the shared Lineage app reusable. Otherwise, add the changes in the LOSP fork of `SetupWizard`:

- `values/strings.xml`: override `os_name` as `LOSP`; revise the recovery labels, feature heading, telemetry text and privacy policy URI as listed above.
- Translation resources/catalog: update corresponding user-visible brand phrases or intentionally fall back to LOSP default values; ensure strings with legally meaningful privacy claims and URLs are reviewed for accuracy.
- `drawable/logo.xml` (or a new LOSP vector referenced through a retained `logo` resource): replace Lineage emblem with LOSP project mark.
- `values/colors.xml`: rename or override `lineage_accent` to a LOSP-owned semantic accent, then set the finish arrow treatment consistently. Avoid broad overrides to system primary/on-primary colors.

Because `services_privacy_policy_uri` and telemetry statements describe real services and data handling, settle the LOSP policy endpoint and telemetry ownership before changing those resources. If there is no LOSP equivalent, remove/disable that ROM services page rather than falsely rebranding Lineage’s policy/service claims.

### 2. Pixel/Google wizard identity strings

In A17’s Pixel expressive overlay equivalent, keep LOSP overrides for the four A16 keys (`bc_welcome_message`, `deferred_setup_wizard_title`, `device_name`, `setup_wizard_title`) if those keys still exist. Verify every override against A17 resources and the actual overlayable policy. Do not replace Google, Pixel, Google account, legal, Terms of Service or retail/demo labels owned by Google.

### Restrained visual treatment

Use LOSP’s mark and a small, deliberate teal accent only on ROM-owned wizard UI. A candidate accent can be selected from LOSP’s product palette, but do not copy recovery `#10C8C8` or `#007A7A` without checking contrast, light/dark modes, and whether system dynamic colors already supply this surface. Keep primary button colors, text/background roles, Google Sans, Pixel illustrations, Material 3 Expressive shapes and dynamic color under Google/system control. The Lineage wizard’s own optional screen accent may be changed after contrast checks; avoid recoloring the whole Pixel flow.

## Resources to leave untouched

- Google/Pixel logos, legal text, privacy terms, Google account screens, Google restore, Pixel Terms of Service, retail demo identifiers/URLs/signatures, Google Sans fonts, setup provisioning feature flags and Google/Pixel setup handoff actions.
- System Material primary/on-primary resources and dynamic color settings.
- Generic navigation, accessibility, locale, SIM/network, date/time, device information and work-profile wording.
- Package names, modules, permission allowlists, activity/action identifiers, script URIs and source attribution comments in this branding-only pass.
- Pixel expressive illustrations and motion assets unless a separate visual redesign explicitly replaces them with new commissioned LOSP art.

## Recommended commits

1. **SetupWizard: apply LOSP ROM branding** — project-owned string overrides (including translations), correct privacy destination/telemetry claims, and LOSP logo resource. Keep Google/Pixel surfaces out of this commit.
2. **Pixel SetupWizard: brand expressive ROM identity as LOSP** — A17 expressive RRO’s four verified LOSP identity string overrides and product inclusion if missing. Preserve Pixel assets and Google integration resources.
3. **SetupWizard: apply restrained LOSP accent** — optional and separate; only ROM-owned accent/finish resources after color contrast and dynamic-color review. Omit if the LOSP logo and naming are sufficient.

If A17’s build provides a single clean LOSP overlay package for app strings/logo/colors, keep that customization together in one product-owned overlay rather than patching upstream Lineage resources directly.

## Recommended validation and build targets (not run)

First restore/inspect the A17 blazer device/vendor product makefiles and confirm `WITH_GMS=true` inheritance. Then build the smallest affected modules:

- `m LineageSetupWizard` (or the module-specific `m LineageSetupWizard`) to validate ROM wizard resources.
- `m PixelSetupWizardOverlayExpressive` for the RRO module, if the A17 module retains that name.
- If using a new LOSP overlay, build that overlay module directly.
- Build a blazer product package/build target after the individual modules to validate product inclusion and overlay priority. Do not rely on standalone module build as proof of product inclusion.

After building, inspect `out/target/product/blazer/product/app/LineageSetupWizard/LineageSetupWizard.apk` (or its installed partition path), `out/target/product/blazer/product/overlay/PixelSetupWizardOverlayExpressive.apk`, and any LOSP overlay APKs. Use `aapt2 dump resources` (or the branch’s equivalent resource inspection tool) to verify the final values of `os_name`, visible Lineage strings, logo reference and expressive overlay strings. Check the generated product `installed-files`/module list and overlay package state to prove inclusion and priority. Finally perform an on-device first-boot/deferred-setup walkthrough in both light/dark and dynamic-color states, including setup completion and restore handoff.

## Concrete unresolved checks before implementation

1. Supply or sync A17 `device/google/blazer`, `vendor/lineage`, `vendor/pixel-style`, and relevant GMS/prebuilt product definitions to confirm actual `WITH_GMS=true` inheritance and overlay inclusion.
2. Locate A17’s Pixel Setup Wizard expressive overlay source and compare its keys and `overlayable` policy with the A16 resource overrides.
3. Verify the LOSP privacy policy URL and whether telemetry is actually sent to LOSP before changing visible privacy/diagnostic statements.
4. Confirm the actual LOSP recovery product name and choose the correct label for the recovery update page.
5. Determine whether a product-owned overlay can override Lineage app strings, drawable and colors cleanly; prefer that over changing shared upstream source if available.
