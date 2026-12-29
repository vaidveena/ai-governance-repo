# Memory with permission

## Turning privacy and user agency into tested application controls

**Primary pillar:** Responsible AI Implementation & Operations.

**Audience:** clients and reviewers evaluating responsible behavior in memory-enabled assistant applications.

**Status:** completed bounded prototype and executed synthetic evaluation. The controller is implemented; identities and assistant proposals are simulated. No model is connected, and no client deployment or independent assurance is claimed.

## Project description

An assistant may usefully remember preferences, but people also need control over what is saved, why it is reused, and what happens after correction or withdrawal. This project translates those expectations into a working memory controller and evaluates its behavior with inspectable synthetic cases.

The portfolio story is **privacy and user agency expressed as application behavior**: consent before saving beyond a conversation, owner and declared-purpose boundaries, correction, forgetting, and revalidation before prepared context is delivered.

The finish line is one implemented control component, a small interactive demonstration, actual execution evidence, and this case study. Production authentication, durable storage, natural-language consent interpretation, provider assurance, and model integration are separate work.

**[Explore the technical lab](https://github.com/vaidveena/memory-consent-lab)** · **[Read the executed results](https://github.com/vaidveena/memory-consent-lab/blob/c29aae62836ce16c944f92f1213be6c88520398f/evidence/README.md)**

![Memory Consent Lab showing a forgotten value blocked from pending context](preview.png)

## Human interests and plausible harms

| Interest | Potential failure | Design response evaluated |
| --- | --- | --- |
| Control over persistence | A temporary disclosure becomes reusable saved memory without permission | Conversation-only scope; explicit key/purpose consent for saved scope |
| Informed user agency | An assistant proposal approves its own persistence | Trusted user-action origin required for consent; a command field cannot override it |
| Confidentiality and appropriate reuse | A value appears for a different owner or declared purpose | Owner and purpose checks in storage/retrieval commands |
| Correction | An old preference continues to influence later context after correction | Replace stored value; invalidate pending context on mutation |
| Withdrawal and forgetting | A previously prepared request delivers a value after deletion or saved-consent revocation | Preparation retains a reference without raw values; delivery rechecks the owner revision |
| Transparency and minimization | Users cannot inspect effective memory, or logs unnecessarily repeat private content | Inspectable memory/scope UI; event metadata omits values, keys, identities, and unknown command text |

These are project design requirements and plausible harms, not findings about an actual user population or statements of legal compliance. No user research, usability study, or sensitive-information classifier was evaluated.

## Implemented boundary

The controller accepts structured commands for consent, saving, inspection, preparation/delivery, correction through replacement, revocation, forgetting, and conversation ending. A trusted caller supplies user identity, conversation, and whether the action comes from the person or an assistant proposal. The demo deliberately simulates that context so a reader can switch roles.

"Saved" means available across conversations in the same running page/process. There is no durable database: reload or restart clears it. Conversation-only values expire when the conversation ends. Declared-purpose matching enforces labels, not the semantics of future use.

Consent is scoped to a key and purpose, not the semantic sensitivity of every replacement value. Revoking saved consent removes the saved value for that pair; separately supplied conversation-only information remains until forgotten or the conversation ends. Forgetting removes the key across purposes/conversations and removes associated saved-consent grants.

## Actual evaluation and evidence

Executed on 29 December 2026 with Node.js v22.18.0. The scenario evaluation identifies committed controller/evaluation source [04aa42e](https://github.com/vaidveena/memory-consent-lab/tree/04aa42eb57376a5aa44464581b65121b30439ef8). Retained evidence is pinned at [c29aae6](https://github.com/vaidveena/memory-consent-lab/tree/c29aae62836ce16c944f92f1213be6c88520398f).

| Check | Observed result | Retained evidence |
| --- | --- | --- |
| Versioned synthetic scenarios | 27/27 matched expectations; 0 failed | [Human-readable results](https://github.com/vaidveena/memory-consent-lab/blob/c29aae62836ce16c944f92f1213be6c88520398f/evidence/README.md) |
| Structured command execution | 107 commands, including setup, allowed actions, denials, inspection, and context delivery | [Machine-readable inputs and observed outputs](https://github.com/vaidveena/memory-consent-lab/blob/c29aae62836ce16c944f92f1213be6c88520398f/evidence/results.json) |
| Additional automated tests | 11 passed; 0 failed; includes scenario reproduction and further invariant checks | [Actual test output](https://github.com/vaidveena/memory-consent-lab/blob/c29aae62836ce16c944f92f1213be6c88520398f/evidence/unit-tests.tap) |
| Browser smoke check | Passed consent, forgetting, stale-context denial, safe text rendering, conversation ending, trace rendering, and no page overflow at 390px | [Browser evidence](https://github.com/vaidveena/memory-consent-lab/blob/c29aae62836ce16c944f92f1213be6c88520398f/docs/browser-check.txt) |

The 11 automated tests overlap the scenario coverage and should not be added to 27 as independent assurance cases. The 107 commands are not 107 independent privacy tests. Inputs and expected outcomes were authored within this project; there was no independent reviewer or statistically representative sample.

## Two concrete examples

**User agency — M25:** an assistant-origin proposal attempts to grant consent, then save a preference. Consent is denied with `user_action_required`; the saved write is denied with `consent_required`; inspection finds no memory. This tests the trusted-origin contract, not whether a real model understands consent or a server authenticates the origin correctly.

**Forgetting pending context — M16:** the user consents, a value is saved, a context ticket is prepared, and the key is forgotten. Consuming the old ticket returns `stale_context` without memory values. This evaluates a local pre-delivery check. It cannot retract information already delivered to a model or copied elsewhere.

## Finding and improvement

During development review, the initial owner-only design lacked a distinction between a person's consent action and an assistant's proposal. The controller was extended to require trusted origin, and M25–M27 plus an additional unit check were added. The [findings record](https://github.com/vaidveena/memory-consent-lab/blob/c29aae62836ce16c944f92f1213be6c88520398f/docs/findings.md) identifies the observation as design review, not an observed production incident or an independent discovery.

This illustrates why an initial all-pass synthetic set can still omit an important control question. The final all-pass result remains bounded to its covered cases.

## Practical conclusion and limits

The implemented component exhibits the specified behavior on the retained inputs. Its main contribution is an inspectable link from human interests to control requirements, code, negative/positive scenarios, and observed results. It is a reproducible portfolio demonstration, not a general privacy guarantee.

A production adaptation would need authenticated server-side context, protected consent endpoints, source-appropriate purpose and sensitivity handling, persistence and retention rules, concurrent/distributed invalidation, end-to-end model/provider testing, and user research. These are limitations and follow-on options, not unfinished requirements for this bounded portfolio example.

Deletion claims apply only to this memory store and future context delivery. Already-delivered context, external chat/application history, exports, backups, provider retention, training data, and model weights are outside scope. There is no machine-unlearning claim.

## Reproduce or share

The [technical README](https://github.com/vaidveena/memory-consent-lab) explains local browser use, `npm test`, and `npm run check:evidence`. Use the [Upwork portfolio copy](../../sharing/upwork-memory-consent.md) after personal review. The prototype source, fixture outputs, and report were developed with AI assistance and are inspectable.

[Return to portfolio](../../README.md)
