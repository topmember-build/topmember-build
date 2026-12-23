# Topmember

**Proof-carrying products: every claim checkable, every result recomputable.**

I build confidential, fair and auditable systems where a stranger can verify the result without trusting me. Privacy, payments, agent tools and developer utilities, mostly TypeScript, Solidity and Gno.

[X @0x_valid](https://x.com/0x_valid)

## Start here

| Project | What it does | Live | Proof |
| --- | --- | --- | --- |
| **[Sotto](https://github.com/topmember-build/sotto)** | Sealed-bid confidential procurement on BNB Chain. FHEVM hides the numbers, Nym hides the messenger. | [Live](https://sotto-eight-iota.vercel.app) | [PROOF.md](https://github.com/topmember-build/sotto/blob/main/PROOF.md) |
| **[Realize](https://github.com/topmember-build/realize)** | Android app for Seeker that prices what long-tail Solana tokens are actually worth when you sell. | [APK](https://github.com/topmember-build/realize/releases/latest) | 130 tests, live wallet check |
| **[Cair](https://github.com/topmember-build/cair)** | Earned wages streaming to the minute, settled over Fiber Network. | [Live](https://use-cair.vercel.app) | [Proof](https://use-cair.vercel.app/proof) |
| **[OfferLens](https://github.com/topmember-build/offerlens)** | Reads a startup offer packet: quote-verified term sheet, clause flags, deterministic equity math. | [Live](https://offerlens-online.vercel.app) | 138 tests |
| **[Attest](https://github.com/topmember-build/attest)** | The truth score for repositories: checks every documentation claim against the code. | [Report](https://topmember-build.github.io/attest/) | 1,709 files, 478 claims |
| **[Reliquary](https://github.com/topmember-build/reliquary)** | Recovers a dead file format from sample files and proves edits against the untouched original app. | [Demo](https://github.com/topmember-build/reliquary/blob/main/media/reliquary-demo.mp4) | 110/110 train, 8/8 held-out |
| **[Tesserae](https://github.com/topmember-build/tesserae)** | Provably fair selection on Gno.land: commit, reveal, draw, verify. | [Live](https://tesserae-draw.vercel.app) | [Proof](https://tesserae-draw.vercel.app/pool/2/proof) |

Earlier work: [Preflight](https://github.com/topmember-build/preflight), [Ebbmark](https://github.com/topmember-build/Ebbmark), [Tidiq](https://github.com/topmember-build/Tidiq), [Portcullis](https://github.com/topmember-build/portcullis), [Trickle](https://github.com/topmember-build/trickle), [Reckon](https://github.com/topmember-build/reckon), [Veilfall](https://github.com/topmember-build/veilfall), [Facsimortis](https://github.com/topmember-build/facsimortis).

## Selected work

### Sotto

Sealed-bid procurement where the buyer's budget and scoring weights and every bid stay encrypted on Zama FHEVM; Nym hides the messenger. Three funded auctions are live on BSC testnet, and only the winner index is ever revealed. 27 tests, a self-audit that found and fixed a score-overflow bug, plus `PROOF.md`, `THREAT_MODEL.md` and `LIMITS.md`.

### Realize

A wallet tells you what your tokens are worth. Realize tells you what would actually land if you sold: paper value next to realizable value, a liquidity slider, plain-language risk, and exit alerts armed with a signed memo. 130 tests and an APK tested on a real Nokia 2.3. On one real wallet: $87.35M on paper, $6.26M realizable.

### Cair

Earned wage access on Fiber: wages accrue per second and any earned amount settles to the worker's node in under a second. Real testnet proof across three nodes and two channels, with a proof page that states what it does not prove.

### OfferLens

An offer letter and option grant become a quote-verified term sheet, clause flags, recruiter questions and deterministic equity math. Every model call shows on a Nexus receipt; every term is verified against the source text. 138 tests.

### Attest

Reads a whole repository in one request (SubQ Savant, 4M context) and checks every documentation claim against the code. 4 repositories, 1,709 files, 3.81M tokens, 478 grounded claims: 455 supported, 13 contradicted.

### Reliquary

Five long-context scouts recover the file format of a dead program from sample files alone. A deterministic verifier round-trips 110/110 training and 8/8 held-out files, and the untouched original app accepts all 118 rebuilt files.

### Tesserae

Provably fair selection: commitments close before the draw, no admin key, no redraw. The realm re-runs the draw on chain and the browser re-runs it for any losing entrant.

## How I build

- **Proof over promises.** Every headline claim points to a test, a transaction, a file or a command.
- **Honest edges.** What is real, what is simulated, what failed and what was not claimed live in the repo, not in a footnote.
- **A 60-second path.** A judge or a stranger can check the work without a wallet or an account.
- **One flagship at a time.** One event, one build, 3 to 5 days, commits to the deadline.

## Stack

TypeScript · Next.js · Solidity · Gno · Node.js
