# Doc vs Code Check: docs/products/docker-capsule/image/updates.md

## Header
- Run timestamp: 2026-11-30-1153
- Doc file: docs/products/docker-capsule/image/updates.md
- Doc type: how-to
- Feature and goal: Keep a Deployed Docker Image Up to Date (GOAL: Expect the new image version to be pulled and running after a deploy)
- Code repo path: /Users/brentonscott/Documents/Development/cc-site/create-content (temporary test path)
- Code check: fail

## Notes on the check
- `DOCUMENTED_FEATURES.md` was not found in the doc repo (searched by name). The feature and goal were taken from the run request.
- The code repo holds the Docker Capsule creation flow only (`pages/create-docker-capsule/`). It has no post-create Deploy page, no "Pull & Deploy" action, and no "Deployed digest" field.
- `ImageReferenceUtility` (`@data/capsule/image-reference.utility`) is imported but its source is not in this repo, so reference-format and registry rules could not be checked.

## Claims list
1. Intro and heading "Keep Your Container Image Up to Date": the feature pulls and deploys a newer version of the image tag. Label: not found. Code: no re-pull or redeploy logic in the repo (`pages/create-docker-capsule/sources/image-docker-create-source.ts:14-19` only maps the reference into the manifest).
2. Prerequisites card label "Personal Team". Label: not found. Code: not in repo.
3. Prerequisites card labels "Code Capsules account", "A Space", "Docker Capsule". Label: not found. Code: not in repo (these are links to other shared pages).
4. Step 1 "On **Deploy**" (screen name). Label: match in part. Code: `pages/create-docker-capsule/docker-capsule-deploy/docker-capsule-deploy.component.html:36` shows a "Deploy" heading for the image type, but only during creation.
5. Step 1 button "**Pull & Deploy**". Label: not found. Code: the Deploy step submit button is "Create Capsule" (`docker-capsule-deploy.component.html`, `app-spinner-button` near the end of the form). No "Pull & Deploy" string in the repo.
6. Step 1 confirm dialog that pulls the configured tag again. Label: not found. Code: no confirm dialog or re-pull action in the repo.
7. Step 2 field "**Deployed digest**" on Deploy. Label: not found. Code: no such field in the repo.
8. Step 2 instruction to compare the digest with the registry. Behavior: mismatch. Code: `docker-capsule-deploy.component.html:44-45` says "The image is copied into Code Capsules' registry and deployed pinned to its digest." The doc implies the tag is re-resolved on each deploy.
9. Step 3 "If the tag now points to a newer version of the image, that version is deployed and the capsule runs it." Behavior: mismatch. Code: `docker-capsule-deploy.component.html:44-45` (pinned to digest), so a moved tag is not picked up.
10. Troubleshooting "Image deploy fails": Image reference misspelled, tag missing, or image private. Code: `pages/create-docker-capsule/sources/image-docker-create-source.ts:12` calls `ImageReferenceUtility.formatError`. The rules are in a file outside this repo. Not found for tag existence or private-image handling.
11. Troubleshooting "Image deploy fails": image must be public on a supported registry such as Docker Hub or GitHub Container Registry. Label: not found. Code: no registry allow-list or visibility check in the repo.
12. Troubleshooting "Newer image not deployed": publishing a new image does not update the capsule, so click **Pull & Deploy** to pull the tag again. Behavior: mismatch. Code: `docker-capsule-deploy.component.html:44-45` (pinned to digest); no Pull & Deploy action exists in the repo.
13. Troubleshooting "Newer image not deployed": referencing an image by digest, change **Image reference** to deploy a different version. Label: "Image reference" match. Code: `pages/create-docker-capsule/docker-capsule-repo/docker-capsule-repo.component.html:51-55` renders `app-docker-image-reference-input`, and `docker-capsule-repo.component.ts:96-97` stores the value. Digest handling not found in the repo.
14. Troubleshooting "The image deploys but the app does not respond": links to Logs and Container requirements. Not a code claim; not checked.

## Tickets

### updates-code-1
- Type: Fix mismatch
- Title: Change the newer-image behavior to match digest pinning.
- Problem: Step 3 says "If the tag now points to a newer version of the image, that version is deployed and the capsule runs it." The troubleshooting entry "Newer image not deployed" says to click **Pull & Deploy** to pull the tag again.
- Evidence: `pages/create-docker-capsule/docker-capsule-deploy/docker-capsule-deploy.component.html:44-45` says the image is "deployed pinned to its digest." No re-pull action exists in the repo.
- Change: Rewrite Step 3 and the "Newer image not deployed" entry to say the capsule runs the digest it was deployed with, and a new version is only deployed when a new deploy is made with the updated image. Remove the claim that the tag is pulled again. Confirm the real update path with the team first.
- Done when: The doc states the digest-pinned behavior, and a reviewer can match each statement to `docker-capsule-deploy.component.html:44-45`.

### updates-code-2
- Type: Verify claim
- Title: Confirm the "Pull & Deploy" action and its confirm dialog exist.
- Problem: Step 1 says "On **Deploy**, click **Pull & Deploy**, then confirm to pull the configured tag again and deploy." The troubleshooting entry repeats the label.
- Evidence: Not found. Searched the create-content repo for "Pull", "redeploy" and "deployed". The Deploy step only has a "Create Capsule" submit button (`pages/create-docker-capsule/docker-capsule-deploy/docker-capsule-deploy.component.html`).
- Change: Confirm the post-create Deploy page in the product app. If the label or dialog differs, update Step 1 and the troubleshooting entry to the real label.
- Done when: The button label and confirm step in the doc match the screen in the product app, and the code file that implements the action is recorded.

### updates-code-3
- Type: Verify claim
- Title: Confirm the "Deployed digest" field on the Deploy page.
- Problem: Step 2 says "On **Deploy**, compare **Deployed digest** with the registry."
- Evidence: Not found in `pages/create-docker-capsule/` or elsewhere in the create-content repo.
- Change: Confirm the field name and location in the product app. If it does not exist, remove Step 2 or replace it with the field that shows the deployed image.
- Done when: The field name in the doc matches the product UI, with its code location recorded.

### updates-code-4
- Type: Verify claim
- Title: Confirm image reference validation and digest support.
- Problem: The troubleshooting entries say a misspelled reference, a missing tag, or a digest reference are handled as described.
- Evidence: `pages/create-docker-capsule/sources/image-docker-create-source.ts:12` calls `ImageReferenceUtility.formatError`, and `:3` imports it from `@data/capsule/image-reference.utility`. That file is not in this repo, so the rules could not be read.
- Change: Read `@data/capsule/image-reference.utility` and confirm that it validates the spelling and tag format, and accepts digest references. Update the troubleshooting text if the rules differ.
- Done when: A reviewer can point to the validation code that backs each troubleshooting statement.

### updates-code-5
- Type: Verify claim
- Title: Confirm the supported registries and private-image behavior.
- Problem: The troubleshooting entry says the image must be public on a supported registry, such as Docker Hub or GitHub Container Registry.
- Evidence: Not found in the create-content repo. No registry list or visibility check was located.
- Change: Confirm the supported registries and the private-image behavior in the backend or the registry utility. Update the doc to list only the confirmed registries.
- Done when: The registry list in the doc matches the code or backend config, with its location recorded.

### updates-code-6
- Type: Verify claim
- Title: Confirm the "Personal Team" label in the prerequisites.
- Problem: The prerequisites card says "Sign up and open your Personal Team."
- Evidence: Not found in the create-content repo.
- Change: Confirm the team label in the product app. Update the card text if the label differs.
- Done when: The label in the doc matches the product UI.
