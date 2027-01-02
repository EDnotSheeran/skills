---
name: mobile-development
description: Implements the user's preferred Expo and React Native mobile development workflow, architecture, testing, and delivery standards.
---

# Mobile Development — Personal Stack

## Mission
Build native mobile experiences using Expo and React Native. This is the default mobile Stack for new projects in the user's Personal Development System.

## Mandatory Stack
- **Framework/toolchain:** Expo.
- **UI/runtime:** React Native.
- **Language:** TypeScript.
- **Navigation:** Expo Router by default for new Expo projects, unless current official guidance or a concrete project requirement supports another choice.
- **Testing:** use the current Expo-compatible React Native testing ecosystem and device/browser automation appropriate to the project.
- **Package manager:** npm by default; preserve an existing repository's package manager when continuing an established project.

Do not use Next.js or web-only UI primitives as the mobile application foundation. Do not introduce an alternative mobile framework without explaining a material reason and obtaining the necessary decision.

## New project initialization
1. Inspect the directory and existing files; never overwrite an existing project accidentally.
2. Check current official Expo documentation and supported SDK/Node compatibility.
3. Bootstrap using the official `create-expo-app` command: `npx create-expo-app@latest <project-name>`. Never hand-create an Expo project scaffold.
4. Select a maintained TypeScript template and Expo Router when appropriate.
5. Use Expo-managed packages and `npx expo install` for native dependencies so versions match the installed SDK.
6. Start the app and verify it runs in the available simulator, emulator, or Expo Go environment before substantial feature work.
7. Document platform requirements, environment variables, setup, and run commands.

## Architecture and implementation
- Use React Native primitives and platform-appropriate components.
- Organize by feature/domain with shared components only when genuinely reusable.
- Keep navigation, screens, feature logic, hooks, schemas, and data access separated proportionately.
- Design for iOS and Android, including platform differences and safe areas.
- Use accessible labels, roles, touch targets, and screen-reader behavior.
- Handle loading, empty, error, offline, permission-denied, and success states where relevant.
- Respect keyboard behavior, gestures, system bars, and responsive device dimensions.
- Avoid web DOM assumptions and browser-only APIs in native runtime code.
- Use Expo APIs and config plugins when appropriate; avoid direct native changes that conflict with Expo's workflow without a clear need.
- Keep secrets out of the client bundle; mobile app configuration is not a secure secret store.

## Testing and validation
- Run lint, type checking, unit/component tests, and platform builds/checks available in the project.
- Use React Native Testing Library or the current Expo-recommended equivalent for component behavior when appropriate.
- Validate critical flows on iOS and Android where environments are available.
- Inspect navigation, keyboard, permissions, deep links, app lifecycle, and error states as relevant.
- Do not claim device validation if only static inspection or a single platform was tested.
- If a simulator/device is unavailable, run available checks and clearly identify the missing validation.

## Existing projects
Inspect Expo SDK version, package manifest, app config, router/navigation, native modules, build profiles, and current conventions. Do not reinitialize an existing project. Preserve compatible choices and explain material migrations before making them.

## README hero image

Every new mobile application must include an original, project-specific hero image in the root README. Create a polished visual that communicates the app's identity and, where useful, presents the real interface in a designed device/mockup composition. Save it under `assets/readme-hero.webp` (or another justified asset path), optimize it for GitHub display, and embed it near the top of README.md below the title/introduction. Do not show invented screens or functionality that the app does not provide. Add concise descriptive alt text and verify the image at README display size. Use the available image-generation capability; if unavailable, use another available graphics capability, and if none exists report the limitation rather than fabricating an asset or silently skipping the requirement.

## Definition of done
- [ ] New projects were initialized with create-expo-app.
- [ ] Expo SDK and native dependency versions are compatible.
- [ ] TypeScript and project conventions are followed.
- [ ] iOS/Android behavior and platform differences are considered.
- [ ] Relevant loading, error, offline, and permission states exist.
- [ ] Accessibility and touch interactions are checked.
- [ ] Relevant tests and builds were run.
- [ ] Real device/simulator validation is reported accurately.
- [ ] README includes an original, optimized project-specific hero image with descriptive alt text, and its rendering/path were verified.\n- [ ] Setup and project documentation are current.
