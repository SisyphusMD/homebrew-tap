# #44 Move the short formula checks to the light runner pool

- Kind: issue, state: closed, by cody, created 2026-11-28T19:18:53-08:00
- Labels: none; milestone: none

Part of bryantserver/k8s#2956: only short, light jobs go to the light runner pool (Cody, 2026-11-28: "only light jobs should go to light runners").

Move this repo's two short checks to `runs-on: ${{ vars.LIGHT_RUNNER || 'ubuntu-latest' }}`: Formula syntax (14 s average, 33 s max) and Formula provenance (2 s average, 7 s max). Neither uses Docker, services or a container.
