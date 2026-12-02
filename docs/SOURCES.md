# Sources, models, datasets and licences

Record the licence and the date opened for every item. Anything not written during the submission period must be disclosed.

## Rules and hackathon

- Kiroween 2026 official rules and overview (Devpost), saved Nov 12, 2026: https://kiroween.devpost.com/rules

## Problem evidence (from the validation doc v2; open and verify each)

- WHO deafness and hearing loss: https://www.who.int/health-topics/hearing-loss
- Global Burden of Disease 2019, hearing loss (Lancet): https://www.thelancet.com/journals/lancet/article/PIIS0140-6736(21)00516-X/fulltext
- RNID evidence review: https://rnid.org.uk/what-we-do/evidence-hub/access-to-healthcare-evidence-pack/evidence-review/consequences-for-healthcare/
- Physician-patient communication failure and medication errors: https://pubmed.ncbi.nlm.nih.gov/22904014 (opened Nov 21, 2026: Mira et al., Fam Pract 2013, patients over 65. This is **not** the Age and Ageing 2020 study cited in CLAIMS.md; see the next line)
- Hearing loss and medication errors, clinician survey (Age and Ageing 2020;49(5):873): https://pubmed.ncbi.nlm.nih.gov/32253433 (opened Nov 21, 2026; source of the "about 10%" figure)
- Hearing loss at the pharmacy (Hearing Journal): https://www.ovid.com/jnls/thehearingjournal/fulltext/10.1097/01.hj.0000935968.26392.01~hearing-loss-at-the-pharmacy-a-qualitative-study-of
- Pharmacy Times, deaf patients: https://www.pharmacytimes.com/view/how-pharmacists-can-better-assist-deaf-patients (opened)
- E-prescription discrepancies (AHRQ PSNet): https://psnet.ahrq.gov/issue/physician-intent-pharmacy-label-prevalence-and-description-discrepancies-cross-sectional
- Sig quality (JMCP): https://www.jmcp.org/doi/10.18553/jmcp.2018.17404
- Consultation recording for patients 50+: https://www.tandfonline.com/doi/full/10.1080/10410236.2019.1669270
- ACCC hearing-aid sales (ABC): https://www.abc.net.au/news/2017-03-02/consumer-watchdog-puts-hearing-aid-industry-on-notice/8319738 ; CHOICE: https://www.choice.com.au/health-and-body/optical-and-hearing/hearing/articles/profit-hungry-hearing-clinics-put-on-notice-by-the-accc-030317
- ACCC report, primary source for the ABC and CHOICE articles (3 March 2017, opened Nov 21, 2026): https://www.accc.gov.au/system/files/Issues%20around%20the%20sale%20of%20hearing%20aids%20-%20Consumer%20and%20clinical%20perspectives.pdf
- AI scribe error study: https://www.researchgate.net/publication/395991766_Clinical_AI_Scribes_in_primary_care_accuracy_error_severity_and_implications_for_clinical_practice (also at https://pmc.ncbi.nlm.nih.gov/articles/PMC13528381/) ; Abridge feedback: https://arxiv.org/pdf/2512.04118 (opened Nov 21, 2026)
- LLM clinical summary hallucination and omission rates, source of the 1.47% and 3.45% figures (Asgari et al., npj Digit Med 2025): https://pubmed.ncbi.nlm.nih.gov/40360677/ (opened Nov 21, 2026)
- GBD 2019 abstract, read through Europe PMC because the Lancet page returned 403 (opened Nov 21, 2026): https://europepmc.org/article/MED/33714390
- PriMock57 evaluation data (Babylon Health), CC BY 4.0, https://github.com/babylonhealth/primock57 (licence checked Nov 22, 2026). Attribution: Papadopoulos Korfiatis, A., Moramarco, F., Sarac, R. and Savkov, A. (2022), "PriMock57: A Dataset Of Primary Care Mock Consultations", ACL 2022. Used for evaluation only: the audio and transcripts stay in `private/primock57/` (not committed); `evals/primock-results.json` holds numbers only. The voices are not used in the demo (the licence does not cover publicity rights).
- Questions to ask an audiologist (Boys Town National Research Hospital, US), candidate replacement source for the Echo Cover checklist, not adopted (NIDCD used instead): https://www.boystownhospital.org/knowledge-center/questions-to-ask-audiologist
- NIDCD, Hearing aids (US National Institutes of Health; US government work), opened Nov 22, 2026: https://www.nidcd.nih.gov/health/hearing-aids. Source for Echo Cover q-total-price, q-inclusions and q-trial-returns, and for "about 1 in 5 who would benefit use a hearing aid".
- CFPB, Medical Credit Cards and Financing Plans (May 2023; US government work), opened Nov 22, 2026: https://files.consumerfinance.gov/f/documents/cfpb_medical-credit-cards-and-financing-plans_2023-05.pdf. Source for Echo Cover q-financing.
- US one-party and all-party recording states (AHCJ): https://healthjournalism.org/blog/2026/07/dear-doctor-your-patient-may-be-recording-this-visit/
- DOJ Trinity Health settlement: https://www.justice.gov/opa/pr/justice-department-reaches-americans-disabilities-act-settlement-trinity-health-systems-iowa

## Models, libraries, datasets (fill as chosen; record licence)

- `idb` 8.0.4 (IndexedDB wrapper, used by `ui/src/platform/idb-store.ts`): ISC licence, checked on the npm registry Nov 12, 2026: https://www.npmjs.com/package/idb
- On-device English speech model (spike S16, provisional): `Xenova/whisper-tiny.en`, Apache-2.0 per its Hugging Face model card (checked Nov 12, 2026): https://huggingface.co/Xenova/whisper-tiny.en . Alternative under evaluation: `Xenova/whisper-base.en`, Apache-2.0: https://huggingface.co/Xenova/whisper-base.en . Both are ONNX conversions of OpenAI Whisper.
- `@huggingface/transformers` 4.3.2 (runs the speech model on the device, `ui/src/platform/asr-worker.ts`): Apache-2.0, checked on the npm registry Nov 12, 2026: https://www.npmjs.com/package/@huggingface/transformers . Pulls in `onnxruntime-web` and `onnxruntime-node` (MIT), `sharp` (Apache-2.0), `@huggingface/jinja` (MIT) and `@huggingface/tokenizers` (Apache-2.0) as its own dependencies (licences checked on npm the same day).
- Drug-name list: `engine/data/drugs.json`, 1,749 generic names (1,755 until Nov 22, 2026; six ordinary words such as "treated" and "dehydrated" removed) built by `scripts/build-drug-list.mjs` from the FDA National Drug Code Directory (`https://www.accessdata.fda.gov/cder/ndctext.zip`, downloaded Nov 13, 2026): substance names of approved human prescription and OTC drugs, salts and everyday words removed, plus 19 UK/INN names (paracetamol, salbutamol, ...). Public domain, CC0 1.0 per https://open.fda.gov/license/ (checked Nov 13, 2026). Generic names only, no brand names.
- English guard: `engine/data/english-guard.json`, built by `evals/src/build-english-guard.ts` from `/usr/share/dict/web2` (Webster's Second International Dictionary, public domain, as shipped with macOS/FreeBSD): only words that would otherwise near-match a medicine.
- Everyday English words: `engine/data/common-english.json` (39,546 words of 4+ letters, about 105 KB gzipped), built by `scripts/build-common-english.mjs` from SCOWL / English Speller Database (ESDB) size 35, US and GB spellings, generated at https://app.aspell.net/create (downloaded Nov 18, 2026). Licence: permissive (use, copy, modify, distribute and sell, without fee) provided the copyright and permission notice is kept; the full notice is copied into the file's `licence` field. Copyright 2000-2026 Kevin Atkinson; most underlying sources are public domain (12dicts, ENABLE2K). Used so an ordinary word just before a dose is never taken for an unknown medicine name.
- Sample consult audio: `apps/echo-care/public/samples/` (care-01, care-02) and `apps/echo-cover/public/samples/` (cover-01, cover-04, cover-02). Original recordings made Nov 21, 2026 for this project, reading a recording script kept outside the repo (fictional script, no real patient, customer or business). Speaker: the project owner, release signed Nov 21, 2026 (docs/RELEASES.md). Processed on the owner's Mac with ffmpeg (trim, loudness normalisation, MP3 via LAME at 24 kHz mono, 48 kbps); ffmpeg is a local tool and is not shipped. Splits checked by transcribing each segment with whisper-large-v3-turbo (MIT, already listed under the speech spike).
- App icons: `apps/*/public/icons/icon.svg`, original artwork drawn for this project on Nov 21, 2026 (a shield with five sound bars on blue for Echo Cover, the logo supplied by the project owner in the Echo Cover design pack, changed on Nov 23, 2026; the Echo Care icon is the logo supplied by the project owner in the Echo Care design pack, a receipt with a tick on `#2F695D`, changed on Nov 23, 2026). PNG sizes are rendered from the SVG by `ui/scripts/build-icons.mjs` with Playwright's Chromium. No third-party marks or icon sets.
- Echo Care design pack (`echo-care-design-full.zip`, supplied by the project owner; layout, colours, copy and the logo; implemented in `apps/echo-care/src/design/`). Third-party parts inside it:
  - Font: Atkinson Hyperlegible Next, SIL Open Font License 1.1, Copyright 2020-2024 The Atkinson Hyperlegible Next Project Authors (https://github.com/googlefonts/atkinson-hyperlegible-next). Self-hosted from the npm package `@fontsource-variable/atkinson-hyperlegible-next` 5.3.0 (same licence; only the upright variable-weight files are bundled), so no request goes to Google Fonts. The package's `LICENSE` is in `node_modules` and the licence text travels with the built font files.
  - Icons: Lucide, ISC licence (https://lucide.dev), the icons listed in the pack's `ICONS.md`, copied as SVG paths into `apps/echo-care/src/design/icons.tsx`. The pack's two drawn icons (`exclamation-mark`, `square-plus`) are edits of Lucide shapes.
  - Illustration: the doctor on Home is "Man Health Worker" (medium skin tone) from Fluent Emoji (Flat), Microsoft, MIT licence (https://github.com/microsoft/fluentui-emoji), embedded in `apps/echo-care/src/design/Brand.tsx`. The caption words in the drawing are an example, not a transcript.
  - Logo: supplied by the project owner (`apps/echo-care/src/design/Brand.tsx`, `apps/echo-care/public/icons/icon.svg`).
- Echo Cover design pack (`echo-cover-design-pack.zip`, supplied by the project owner; layout, colours, copy and the logo; implemented in `apps/echo-cover/src/design/`). Third-party parts inside it:
  - Font: Atkinson Hyperlegible Next, SIL Open Font License 1.1, as recorded for Echo Care above; the same self-hosted package is used.
  - Icons: Phosphor Icons, MIT licence, Copyright (c) 2020 Phosphor Icons (https://phosphoricons.com): 22 icons (duotone, and bold for check, plus, minus, caret and external link) listed in the pack's `icons/`, copied as SVG paths into `apps/echo-cover/src/design/icons.tsx`.
  - Logo and the two-offers illustration: supplied by the project owner (`apps/echo-cover/src/design/Brand.tsx`, `apps/echo-cover/public/icons/icon.svg`). The prices in the illustration are made up.
- Speech check: Silero VAD v6 model, `ui/src/platform/models/silero-vad-v6.onnx` (2.3 MB, SHA-256 1a153a22…8788e3), MIT, Copyright (c) 2020-present Silero Team; licence copied next to the file (`SILERO-VAD-LICENSE`, from https://github.com/snakers4/silero-vad, checked Nov 21, 2026). The file was taken unmodified from the `@ricky0123/vad-web` 0.0.31 npm package (ISC), which is not itself a dependency. Framing follows that package's `silero.js` (64-sample context per 512-sample frame).
- `onnxruntime-web` 1.31.0-dev.20260914-8d85527a0 (runs the speech check in the speech worker): MIT, already installed as a dependency of `@huggingface/transformers`; now a direct dependency of `@echo/ui` at the same version, so only one copy is bundled.
- Label reading (OCR): not used. The user types the three label fields while their photo is shown on screen; the photo is never stored or sent.
- Hosted model for extraction (capped proxy): not used. This version makes no cloud model calls: there is no proxy, no API key and no server; extraction is the on-device rules extractor.
- Hindi/Hinglish model Shruti (stretch only): https://huggingface.co/udgamlabs/Shruti , Apache-2.0 per its card

## Development and test tools (not shipped to users; licences checked on npm Nov 13, 2026)

- `@modelcontextprotocol/server` and `@modelcontextprotocol/client` 2.4.0 (eval MCP server and its test): Apache-2.0. `zod` 4.6.7: MIT.
- `@playwright/test` 1.65.0 and its Chromium download: Apache-2.0.
- `@axe-core/playwright` 4.14.0 and `axe-core` 4.14.0 (accessibility checks): MPL-2.0. Used unmodified as test dependencies.
- `@testing-library/react` 16.3.3 and `@testing-library/dom` 10.4.2: MIT.
- `vite-node` 2.1.8 (runs the eval harness): MIT.

## Pre-existing work disclosed

None. No code was written before the submission period. The first commit (`523680d`, Nov 12, 2026) holds the project scaffold plus the planning material the build started from: steering, specs, the docs in this folder, and the `seed/` starter files, since removed.

**Owner to confirm** that this planning material was also written after Oct 30, 2026.

## Pinned model revisions

Speech models are loaded from Hugging Face at these exact commits (`MODEL_REVISIONS` in `ui/src/platform/whisper-models.ts`, checked Nov 28, 2026), so an upstream change cannot alter the apps or the numbers in docs/SPIKES.md without a code change here.

| Model                                 | Commit                                   |
| ------------------------------------- | ---------------------------------------- |
| Xenova/whisper-tiny.en                | 79fb389fc764e7c395bd330e9531d9d32ada7049 |
| Xenova/whisper-base.en (default)      | 95bf40a508535962c6483ead40270b2e32267508 |
| Xenova/whisper-small.en               | fa16a75f5d91e83ecb6a2ccb690f14d91ef00ca4 |
| onnx-community/whisper-large-v3-turbo | 360ebcde2559d60bb474678be3c1de9ef347d01a |

The speech runtime (onnxruntime-web WebAssembly files) is fetched from jsDelivr by the transformers.js version pinned in `pnpm-lock.yaml`. The apps send a Content-Security-Policy that allows only their own files, Hugging Face and jsDelivr.
