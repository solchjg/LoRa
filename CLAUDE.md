# CLAUDE.md

Site survey firmware and documents for LoRa links at the remote sensor sites of `solchjg/tdisplay-s3-amoled`. `README.md` links each document.

- `firmware/scanner/`: the site connectivity scanner on the Heltec WiFi LoRa 32 V3, phase 1 of `docs/site-scanner-plan.md`. Its phone page is `web/index.html`, published by `pages.yml`.
- `firmware/survey/`: the LoRaWAN site survey (`docs/survey.md`).
- `components/scan_core/`: the pure core, no ESP-IDF headers, tested in `tests/host/`. Keep new logic there.
- `shared/`: the submodule `solchjg/esp-idf-components`. Change components there, then bump the pin here.

## Commands

```bash
git submodule update --init
ruff check .
pytest tests/host -q

# In firmware/scanner or firmware/survey, with IDF v6.0.2 exported
idf.py -B build -DSDKCONFIG=$PWD/build/sdkconfig set-target esp32s3
idf.py -B build -DSDKCONFIG=$PWD/build/sdkconfig build
```

CI runs the lint and host tests and builds both programs.

## Rules

- **LoRaWAN keys never go into git**; this repository is public. The survey reads them from `sdkconfig.keys`, which is ignored: only `sdkconfig.keys.example` is committed. The scanner takes them from the phone page.
- Never commit `build/` or a generated `sdkconfig`; do commit `sdkconfig.defaults`.
- The requirements and pass marks in the plan are the user's to approve.
