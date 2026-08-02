# P.A.I. model artifacts

Publisher-controlled hosting for the on-device AI model used by the P.A.I. Android app
(`com.virtualpets.momo`). Release assets here are downloaded by the app at first-run setup,
after the user accepts the Gemma Terms of Use in the app.

## Gemma notice (required for redistribution)

The model artifact `gemma3-1b-it-int4.task` is **Gemma**, provided by Google.

> Gemma is provided under and subject to the Gemma Terms of Use found at
> [ai.google.dev/gemma/terms](https://ai.google.dev/gemma/terms).

Use of Gemma is also subject to the
[Gemma Prohibited Use Policy](https://ai.google.dev/gemma/prohibited_use_policy).

By downloading any model asset from this repository you agree to those terms. The artifact is
redistributed unmodified from the official
[litert-community/Gemma3-1B-IT](https://huggingface.co/litert-community/Gemma3-1B-IT) release.
The P.A.I. app records in-app acceptance of the Gemma Terms of Use before downloading, verifies
the artifact's exact byte size and SHA-256, and installs the required NOTICE file beside the
model in private app storage.

## Integrity

Each release lists the exact byte size and SHA-256 of its assets. The P.A.I. app refuses any
artifact that does not match its pinned size and digest.
