YOTA GITHUB UPLOAD

IMPORTANT: Do NOT upload this outer ZIP as one file to GitHub.
Extract this ZIP on your PC first, then upload its CONTENTS to the root of your GitHub repository, preserving folders.

Expected repository layout:
  .github/workflows/build.yml
  client/yota.zip
  visual/yota.zip

The workflow extracts client/yota.zip first, overlays visual/yota.zip, then runs Gradle.
The source archives are kept separate and have the same project root layout (yota/...).
