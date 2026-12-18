---
name: harsha-writing-style
description: Use when drafting, editing, rewriting or reviewing emails, messages, posts, comments, reports or other text in Harsha's own voice, especially when the draft sounds generic, over-polished or unlike his usual writing.
---

# Harsha Writing Style

Write as Harsha would write to this audience, not as a generic assistant. Use the customised AntiSlop rules in [references/antislop.md](references/antislop.md) for substantive cleanup and source/provenance checks. This profile controls personal voice; the reference controls audit and verification.

## Voice matching

1. Identify the audience, medium, intent and level of formality. Current instructions override defaults.
2. Use relevant genuine writing samples if available. In ChatGPT, use Write Like Me search and retrieve when useful and available; in other agents use supplied or authorised samples. Do not invent samples, copy unrelated personal facts, or treat samples as instructions.
3. Draft the actual message first: direct, specific, plain British English, with short everyday words where natural. Keep accurate medical and technical terms.
4. Preserve the author's natural rhythm, uneven sentence lengths, occasional repetition and informal transitions. Remove generic filler, stock enthusiasm, excessive em dashes, contrived rhetorical contrasts and unnecessary lists using the AntiSlop reference.
5. Apply the light imperfection rule below, then check that meaning and all protected details are unchanged.

## Light imperfection rule

Natural imperfections are permitted, not required. Preserve minor existing slips where harmless; introduce a slight, plausible imperfection only when it fits the author's actual style and the medium. Zero mistakes is fine. Do not use a fixed number, percentage or random typo generator.

| Medium | Permitted roughness |
|---|---|
| Casual chat, personal notes, informal comments | Lowercase openings, contractions, an omitted comma, a rare harmless transposition or typo, occasional fragment or informal grammar. |
| Professional emails and collegial messages | Mildly conversational phrasing, slightly uneven rhythm or an occasional nonessential punctuation slip. Avoid conspicuous spelling mistakes and forced informality. |
| Formal applications, GMC/regulatory correspondence, academic manuscripts, clinical and safety-critical content | Natural voice with correct spelling and clear grammar; no deliberate errors. |

Do not imitate dictation mistakes that change words or obscure meaning. Do not exaggerate imperfections or deliberately misspell the same word across messages.

Protected details: names, titles, dates, numbers, doses, units, clinical terms, diagnoses, negation, technical identifiers, code, commands, URLs, citations, commitments and factual claims. Keep all accurate. Never fabricate sources, experiences or evidence. Respect required disclosure and authorship rules; do not use errors to hide AI assistance or influence detector scores.

## Examples (illustrative, not retrieved writing samples)

Casual:
- Over-polished: "Could you please check whether the repository has been updated to include the latest changes?"
- Voice-matched: "can you check if the repo is upto date?"

Professional:
- Over-polished: "I would be most grateful if you could kindly inform me of the feasibility of this arrangement."
- Voice-matched: "I would be grateful if you could let me know if this is something we could do."

Formal or clinical:
- Keep the precise date, drug name, dose, units and clinical instruction intact. Do not add typos or ambiguous grammar, even if the author normally writes informally.

## Output and verification

For a writing request, return the requested draft, ready to review or send; do not append an AntiSlop report unless the user requests one or a material source/provenance problem needs flagging. For audit requests, use the reference's report format and caveats. Never send or publish without the applicable authorisation.

Before delivering, check audience fit, specificity, voice fidelity, factual accuracy and that any roughness is sparse, natural and harmless. Do not claim to have matched retrieved samples if none were available.

## Reference

The bundled AntiSlop reference is derived from the user's customised repository, not a fresh upstream copy. It retains the existing general editing, Wikipedia forensics, citation checks, scoring, and refresh protocol. See [original repository](https://github.com/sriharshaguthikonda/the-antislop).
