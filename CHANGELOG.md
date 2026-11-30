# Changelog

This project follows Semantic Versioning for the npm package. Official skills do not have separate versions; they are delivered by the package version.

## [0.1.3](https://github.com/orbit-collective/orbit-skills/compare/v0.1.2...v0.1.3) (2026-11-30)


### Features

* **skill:** add knip analysis to cleanup skill ([03f1411](https://github.com/orbit-collective/orbit-skills/commit/03f1411f1adff10af6991a167d95e9af66794e5f))
* **skill:** add the add-component skill ([5e73b68](https://github.com/orbit-collective/orbit-skills/commit/5e73b68d9517e11a850f62f20cb2932275a7f474))
* **skill:** add the add-migration skill ([4e9fd0c](https://github.com/orbit-collective/orbit-skills/commit/4e9fd0c3e92c7995eda2b333b8e2b0195fb0fed7))
* **skill:** add the add-translations skill ([cc3bc33](https://github.com/orbit-collective/orbit-skills/commit/cc3bc336abc28a87014cd62ea613b3684ae7e269))
* **skill:** add the merge-pr skill ([652a8ee](https://github.com/orbit-collective/orbit-skills/commit/652a8eec3e7b9427be6e381401e41b8a932935ba))
* **skill:** add the sync-branch skill ([128ad42](https://github.com/orbit-collective/orbit-skills/commit/128ad4209fe8fa81bec54a40294277db3764d28e))


### Bug Fixes

* **skill:** add long series and stray formatter guidance to commit ([7606303](https://github.com/orbit-collective/orbit-skills/commit/7606303caf1e7c5e8cd1f5032b142cc45fd310ca))
* **skill:** add the current Orbit invariants to the review skill ([f5cb31e](https://github.com/orbit-collective/orbit-skills/commit/f5cb31eadfc92609b21b9201a2f82bfe9d4ed78b))
* **skill:** add the icon, translation and story caveats to cleanup ([6d90544](https://github.com/orbit-collective/orbit-skills/commit/6d90544471d547136232e4af403cb085ca77cb15))
* **skill:** bring create-pr in line with the current CI jobs ([617c921](https://github.com/orbit-collective/orbit-skills/commit/617c9210b7a0ac94b7ccb7d5c198056c788ea3b2))
* **skill:** check for shared lang files before cleanup deletes a pair ([5f92b14](https://github.com/orbit-collective/orbit-skills/commit/5f92b14b1dfacc8f39f98362dcefae34c6ccc5de))
* **skill:** correct how add-migration tests and copies ([ab714be](https://github.com/orbit-collective/orbit-skills/commit/ab714be94bdc827218e8f11b545ba772712d5fd0))
* **skill:** correct the install flags and checks in deps-update ([3df8d90](https://github.com/orbit-collective/orbit-skills/commit/3df8d901b0318cb90a426bf6216ed3e2d39f728e))
* **skill:** cover the Storybook, oxfmt and drift failures in fix-ci ([b705ee9](https://github.com/orbit-collective/orbit-skills/commit/b705ee97fa6d0f10d1a2fff56155e04acd42ada4))
* **skill:** drop the last legacy-peer-deps reference from deps-update ([fec00f6](https://github.com/orbit-collective/orbit-skills/commit/fec00f67cc60a2420ed549b53b566c9acfe82439))
* **skill:** keep the cleanup fixers inside the requested scope ([f461ed3](https://github.com/orbit-collective/orbit-skills/commit/f461ed3dd1f912e1b465c79ceea0c6baba17cfd5))
* **skill:** make document-feature match how the docs are maintained ([a8a5216](https://github.com/orbit-collective/orbit-skills/commit/a8a5216bd5077fef280eaceaa0f943770b47749b))
* **skill:** make merge-pr safer about threads, branches and the head commit ([4df39c6](https://github.com/orbit-collective/orbit-skills/commit/4df39c62b250fda4bd77130d6ec7d99e947cd6bb))
* **skill:** make the document-feature link check and index step complete ([dfe848f](https://github.com/orbit-collective/orbit-skills/commit/dfe848f34e6e749bf2e2e8e1b84ab9f95005ff2d))
* **skill:** read every page of review threads in merge-pr ([ae69b04](https://github.com/orbit-collective/orbit-skills/commit/ae69b047b8420d34cace3b95a0468b52d6a789b8))
* **skill:** refresh frontend-polish for the current design system ([ddeedeb](https://github.com/orbit-collective/orbit-skills/commit/ddeedeb594df60d9fa054e5efb1fb5f6856f0a3c))
* **skill:** refresh the guide mapping and checks in extend-orbit ([b4cc6a4](https://github.com/orbit-collective/orbit-skills/commit/b4cc6a4d96c94f07c47690c2daac4fd9464b1046))
* **skill:** require a keyboard way to read truncated text in frontend-polish ([53a88d6](https://github.com/orbit-collective/orbit-skills/commit/53a88d6873e74d9f017a82edbaa45cc8e14272a3))
* **skill:** restore only the stash sync-branch created ([60c9d98](https://github.com/orbit-collective/orbit-skills/commit/60c9d98487786bb34be7026dae26526a211fca30))
* **skill:** update responsive-check for Tailwind 4 and the command palette ([a0b55c7](https://github.com/orbit-collective/orbit-skills/commit/a0b55c7669a4429f606553c9849c0efe17d79c39))
* **skill:** update the test and verification steps in fix-review ([071fd06](https://github.com/orbit-collective/orbit-skills/commit/071fd06d76edbf1d93018492119029c94cd394fa))
* **skill:** verify the remote and lock the SHA before create-pr force-pushes ([e9449d1](https://github.com/orbit-collective/orbit-skills/commit/e9449d1b481617117ec370537e596087816e2749))

## [0.1.2](https://github.com/orbit-collective/orbit-skills/compare/v0.1.1...v0.1.2) (2026-10-03)


### Features

* add new skills for code review, CI fixes, dependency updates, and PR creation ([8ac1716](https://github.com/orbit-collective/orbit-skills/commit/8ac1716f35dc8746b727a3de8dea923087b07c6b))
* **skill:** add commit and responsive-check skills for improved commit management and layout auditing ([9c3a087](https://github.com/orbit-collective/orbit-skills/commit/9c3a0879f31ebce434d93d60ce9f851110f2e74e))
* **skill:** add commit skill for managing logical commits in the Orbit repository ([a52aa06](https://github.com/orbit-collective/orbit-skills/commit/a52aa06457ac7576ccfa1c343a2c28a2df19b220))
* **skill:** add create-pr skill for automated pull request creation ([107529e](https://github.com/orbit-collective/orbit-skills/commit/107529ee370c13c0c51198d67edc76b2a9594d6a))
* **skill:** add deps-update skill for managing dependency updates ([0bb04d1](https://github.com/orbit-collective/orbit-skills/commit/0bb04d1b9463d94513e0c9395be0e129dd7feae2))
* **skill:** add extend-orbit skill for guided extensibility implementation ([82dd41e](https://github.com/orbit-collective/orbit-skills/commit/82dd41ed2095de423651244940dbf461a62e84fb))
* **skill:** add fix-ci skill for diagnosing and resolving CI failures ([a3dafaa](https://github.com/orbit-collective/orbit-skills/commit/a3dafaaf7a6e36b913044cb88b38c9671486f00e))
* **skill:** add fix-review skill for addressing code review findings ([3120aa4](https://github.com/orbit-collective/orbit-skills/commit/3120aa4459eefd79ad5d020df80dd50e17d7f511))
* **skill:** add responsive-check skill for auditing and fixing layout responsiveness across devices ([3c81814](https://github.com/orbit-collective/orbit-skills/commit/3c818143bc3d99e62ac63f709598fb71f4efadf4))


### Bug Fixes

* **skill:** clarify commit and PR handling instructions in SKILL.md ([7bec832](https://github.com/orbit-collective/orbit-skills/commit/7bec8329d8d5230de38d2a73ace048eadeae2bec))

## [0.1.1](https://github.com/orbit-collective/orbit-skills/compare/v0.1.0...v0.1.1) (2026-10-03)


### Features

* add cleanup skill documentation for code maintenance ([7c11dd9](https://github.com/orbit-collective/orbit-skills/commit/7c11dd9edb03538f4238ce19fdfacd51ba6d6303))
* add frontend polish skill documentation for UI/UX improvements ([bf9c53b](https://github.com/orbit-collective/orbit-skills/commit/bf9c53b6ce96b0dbdabcb6b7718ccff9a9e5f4ed))
* add new skills for code review, frontend polish, and cleanup ([a579f98](https://github.com/orbit-collective/orbit-skills/commit/a579f982f74588ef506eeb8ff6a937421f0efd73))
* add release management configuration and git hooks ([8d220e2](https://github.com/orbit-collective/orbit-skills/commit/8d220e29a1c482d0116d0f7b59b6c9d8c6c2a41f))
* add review skill documentation for code assessment process ([d96cd28](https://github.com/orbit-collective/orbit-skills/commit/d96cd28ed56fc5d298c7482f29b85e7fa5ae33ad))
* add version consistency validation across package files ([d606397](https://github.com/orbit-collective/orbit-skills/commit/d6063972ddcfd35bc6f687b4c1b661a5d14304b8))


### Bug Fixes

* bump version to 0.1.1 for package updates ([4a77e9d](https://github.com/orbit-collective/orbit-skills/commit/4a77e9da0e9c5d9f55a82a202fa7185b8db712bd))
* correct version number in package.json and update changelog date ([c3934d4](https://github.com/orbit-collective/orbit-skills/commit/c3934d4c6c08dbd42ad260e79dd64934826c4405))

## 0.1.0 (2026-10-02)

First public release candidate of `@orbit-collective/skills`.

- Manage official Orbit skills for Codex and Claude Code through direct commands or an interactive terminal menu.
- Install, inspect, update, and safely uninstall selected skills with dry-run support and structured summaries.
- Detect local changes and conflicts using managed metadata and content fingerprints.
- Recover interrupted updates, inspect cooperative locks, and clean verified completed backups.
- Produce versioned JSON for catalog, skill information, status, and diagnostics.
- Validate package contents and exercise the packed tarball in an isolated environment before publication.
