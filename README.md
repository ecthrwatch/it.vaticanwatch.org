# it.vaticanwatch.org

Static-output mirror for **it.vaticanwatch.org** (deploy target for AWS Amplify).

The Astro source-of-truth is at https://github.com/ecthrwatch/astro-ecthrwatch-testing-1/tree/main/sites/vaticanwatch.org/. This repo receives `dist/` from per-locale Astro builds (`LOCALE=it npm run build`) via overlay rsync + push.

Established: step-0438 (2026-05-12).
