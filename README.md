# Empirical Evaluation of Google AI Edge Eloquent on Windows

An independent, single-device evaluation of **Google AI Edge Eloquent v1.7.0** on **Microsoft Windows 11 Pro**, by **fund_aaron** (December 2026).

Eloquent is an offline, subscription-free speech-to-text application that pairs local automatic speech recognition (ASR) with on-device Gemma-based text cleanup. This report tests whether it works as a free, private dictation tool for technical writing.

**Full paper (7 pages, PDF):** [Empirical_Evaluation_of_Google_AI_Edge_Eloquent_on_Windows.pdf](Empirical_Evaluation_of_Google_AI_Edge_Eloquent_on_Windows.pdf)

**Custom dictionary used in Phase 2:** [eloquent_dictionary.txt](eloquent_dictionary.txt) — 55 entries, newline-separated.

## Method

A four-phase evaluation using controlled dictation scripts containing academic, mathematical, LaTeX, and software-engineering terminology, dictated on a single Windows device using its built-in microphone:

1. **Phase 1** — Filler removal, prose cleanup, and semantic self-correction (backtracking)
2. **Phase 2** — Domain-specific vocabulary recognition, before and after importing a custom dictionary
3. **Phase 3** — Output style rewriting (Short, Key points, Formal) and long-clip stability
4. **Phase 4** — Fully offline inference under Airplane Mode

## Results

| Phase / Capability | Score | Primary finding |
| --- | --- | --- |
| Filler removal & prose | 8.0 / 10 | Reliable removal of hesitations and clean punctuation |
| Semantic backtracking (P1) | 6.0 / 10 | Literalized self-corrections instead of rewriting intent |
| Technical vocabulary (P2) | 4.0 → 8.5 / 10 | Dictionary import resolved nearly all homophone errors |
| Style rewriting (P3) | 0.0 / 10 | All three styles returned identical verbatim text |
| Stability (long clips) | Mixed | Single-word hallucination ("Fuck.") on a continuous ramble |
| Offline execution (P4) | Pass | Fast, zero-error local inference under Airplane Mode |

### Key findings

- **Custom dictionary import is the headline feature.** Accuracy on technical jargon rose from **4.0/10 to 8.5/10** after importing the 55-entry dictionary: `cloud lib` → `matplotlib`, `cloud code` → `Claude Code`, `theorems.text` → `theorems.tex`. This is genuine decoder-level conditioning, not post-hoc string replacement.
- **Style rewriting does not work in v1.7.0.** Short, Key points, and Formal all returned the exact same verbatim sentence (0/10 for functional differentiation).
- **Semantic backtracking is not executed.** Mid-utterance corrections such as "no wait, actually Wednesday" are transcribed literally instead of being applied.
- **Long rambles can collapse the ASR buffer.** On one extended utterance the system transcribed normally, then replaced the entire buffer with a single word: "Fuck."
- **Offline mode is real.** The system ran fast, with zero errors, entirely locally under Airplane Mode.

## Verdict

Genuinely useful as a free, private, offline dictation tool for short prompts — once you feed it a custom dictionary. It is not yet a replacement for Wispr Flow or Granola for long rambling dictation or style rewriting.

## Replicate it yourself

1. Install Google AI Edge Eloquent v1.7.0 on Windows.
2. Download [eloquent_dictionary.txt](eloquent_dictionary.txt) from this repository.
3. In Eloquent, go to **Sync → Add from file** and import the dictionary (a newline-separated `.txt` list of your technical jargon).
4. Turn on **"Learn from your edits"** in Sync.
5. Dictate the technical terms and compare recognition before and after the import.

## Limitations

This is a single-user, single-device pilot. It lacks multi-speaker variance, standardized word-error-rate (WER) computation over a larger corpus, quantitative millisecond latency logging, and testing of local audio/video file import. Full details are in Section 5 of the paper.
