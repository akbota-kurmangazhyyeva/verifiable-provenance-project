# Verifiable provenance of LLM outputs on-chain

CSCI 435 Blockchain and Cryptocurrencies, research track project.

The system records a cryptographic commitment to an LLM generation (prompt,
output, model and parameters) on an Ethereum chain, so that the integrity of a
generated artifact and the time it was committed can be checked later by
anyone. The paper also measures what this can and cannot guarantee: a hash on
chain proves that *someone committed this exact text no later than block T*, it
does not prove *which model* produced it.

## Repository layout

| Path               | Contents                                                    |
|--------------------|-------------------------------------------------------------|
| `src/contracts/`   | Solidity contracts                                          |
| `src/provenance/`  | Python library: canonical records, commitments, Merkle tree |
| `test/contracts/`  | Foundry tests for the contracts                             |
| `tests/`           | pytest tests for the Python library                         |
| `scripts/`         | Measurement and plotting scripts                            |
| `data/`            | Generated measurement data (CSV)                            |
| `figures/`         | Figures, produced only by scripts in `scripts/`             |
| `tables/`          | LaTeX tables for the paper, produced only by `scripts/`     |
| `lib/`             | Git submodules: forge-std, OpenZeppelin Contracts           |

## Requirements

Versions we use; others may work but the gas numbers in the paper were
produced with exactly these.

- Foundry 1.8.5 (`forge`, `anvil`, `cast`), install with
  `curl -L https://foundry.paradigm.xyz | bash && foundryup -i 1.8.5`
- solc 0.8.37 (Foundry downloads it automatically, see `foundry.toml`)
- Python 3.12 and the packages in `requirements.txt`

## Setup

```bash
git clone --recursive https://github.com/akbota-kurmangazhyyeva/verifiable-provenance-project.git
cd verifiable-provenance-project
# if you cloned without --recursive:
git submodule update --init --recursive

python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

forge build
```

## Tests

```bash
forge test          # contracts (fuzz seed fixed in foundry.toml)
python -m pytest    # Python library (random seeds fixed in the tests)
```

Both suites check the same Merkle root (`test_RootMatchesPythonImplementation`
and `test_root_matches_solidity_test_vector`), so a proof built in Python is
accepted by the contract.

## Reproducing the results

With the virtual environment from Setup active, generate the measurements and
the figure with:

```bash
python scripts/measure_gas.py
python scripts/plot_gas.py
```

The first command starts and stops its own local node. It writes
`data/gas_single.csv`, `data/gas_batch.csv`, and `gas_meta.json`; the second
writes `figures/gas_per_record.pdf`.

The dollar costs (Table 3) and the fit for inclusion-check gas (Eq. 3) are
computed from those CSVs and `data/prices.json`:

```bash
python scripts/usd_costs.py         # writes data/usd_costs.csv, data/verify_fit.json, tables/usd_costs.tex
python scripts/fetch_prices.py      # optional: re-derives data/prices.json, about 10 minutes
```

The gas prices are not read off a gas-tracker website but computed from
block data: base fee plus median priority fee for every Ethereum mainnet
block from 20 to 30 October 2026 (78,953 blocks) and for 26,400 sampled Base
blocks, via `eth_feeHistory` on public RPC nodes. The ETH price is the mean of
CoinGecko's hourly prices on 30 October 2026. Each value in `prices.json`
carries its source, block range and retrieval date. `python scripts/base_l1_fee.py`
adds the L1 data fee that Base charged for real transactions with the same
68-byte calldata as a commit (`data/base_l1_fee.json`, with every transaction
hash).

To create and check a single record yourself, use a separate local node:

```bash
export ANVIL_PRIVATE_KEY=0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80
anvil --port 8545 --hardfork prague
```

In another terminal:

```bash
export ANVIL_PRIVATE_KEY=0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80
export REGISTRY=$(forge create --broadcast --json src/contracts/ProvenanceRegistry.sol:ProvenanceRegistry --rpc-url http://127.0.0.1:8545 --private-key "$ANVIL_PRIVATE_KEY" | python -c 'import json, sys; print(json.load(sys.stdin)["deployedTo"])')
printf 'Name a moon.\n' > prompt.txt
printf 'Europa\n' > output.txt
PYTHONPATH=src python -m provenance.cli commit prompt.txt output.txt example/model --registry "$REGISTRY" --receipt receipt.json
PYTHONPATH=src python -m provenance.cli verify receipt.json
```

## Experiments

Both experiments start their own Anvil node on port 8546 and use the
`provenance.cli` commands above, so they test exactly what a user would run.

**LLM outputs.** `data/exp1_generations.jsonl` holds 24 outputs of
Qwen2.5-1.5B-Instruct (revision `989aa79`, CPU, float32, the model's own
sampling settings, seed 435 + prompt index) for the prompts in
`data/exp1_prompts.json`. They are committed, so the experiments below need
neither the model nor a GPU. To regenerate them (about 3 GB download):

```bash
pip install -r requirements-llm.txt
python scripts/exp1_generate.py
```

Regenerating on the same machine gives identical text; other hardware or
library versions may not.

**Experiment 1, model label.** Commits every output three times, under its
true model id, under another real model's id and under a made-up id, and
verifies each receipt. Writes `data/exp1_results.csv` and
`data/exp1_summary.json`.

```bash
python scripts/exp1_model_label.py
```

**Text encoding.** Commits every output once, rewrites the receipt in nine
forms (NFD, CRLF, trailing space or newline, no-break space, reordered keys,
compact or ASCII-escaped JSON, integers as floats) and verifies each. Writes
`data/encoding_results.csv` and `data/encoding_summary.csv`.

```bash
python scripts/exp_encoding.py
```

The next three scripts start their own Anvil node on port 8545 and need
`forge build` first.

**Experiment 2, front-running.** Copies a pending commit from the mempool and
gets it mined first, against `ProvenanceRegistry` and `KeyedProvenanceRegistry`
(10 runs each, plus a control where the copier pays less). Writes
`data/exp_frontrun.csv`.

```bash
python scripts/exp_frontrun.py
```

**Cost of the fixes.** Gas per commit (20 runs) and of a 64-record inclusion
check for the original, keyed and signed registries. Writes
`data/gas_fixes.csv` and `data/gas_fixes_summary.csv`.

```bash
python scripts/measure_fixes.py
```

**Experiment 3, copy-and-recommit.** A third party re-commits a published
output under its own model label and salt, with and without an earlier commit
by the author, on all three registries. Writes `data/exp_recommit.csv`.

```bash
python scripts/exp_recommit.py
```

## Commitment scheme

```
content_hash = keccak256(canonical_json(record))
commitment   = keccak256(salt || content_hash)      salt: 32 random bytes
```

`record` holds model, prompt, output, generation parameters and creation time
(`src/provenance/record.py`). The salt stops anyone from confirming a guessed
prompt or output against the chain. To prove provenance later, the owner
publishes the record and the salt; anyone can recompute the commitment and look
it up in `ProvenanceRegistry`.

## Contracts

- `ProvenanceRegistry` stores one record per commitment: submitter, block
  timestamp, block number and a model id. The first submission wins and cannot
  be overwritten. A commitment can also be the Merkle root of a batch;
  `verifyInclusion` checks that a single commitment belongs to a committed batch.
- `ProvenanceLog` is the cheaper baseline: it only emits an event, so other
  contracts cannot read it and duplicates are not rejected.
- `KeyedProvenanceRegistry` is the front-running fix: records are keyed by
  `keccak256(submitter || commitment)`, so a copied transaction gets its own
  entry and cannot take over the author's.
- `SignedProvenanceRegistry` keys records by the EIP-712 signer of
  `(commitment, modelId)`, so anyone can relay the transaction and the record
  still names the author.

## Sepolia deployment

This step is optional and was not run for the paper; no Sepolia results are
reported there.

`scripts/sepolia_run.py` deploys both contracts to the Sepolia testnet and
sends the same 52 commit transactions as `measure_gas.py`, with the same
commitments, so each Sepolia transaction can be compared with its Anvil
counterpart. It needs a funded Sepolia account; use a fresh one that holds
only test ether, because its address and transaction hashes are published in
`data/`.

```bash
cp .env.example .env     # then fill in SEPOLIA_RPC_URL and SEPOLIA_PRIVATE_KEY
python scripts/sepolia_run.py
```

It shows the account, balance, gas price and expected cost and asks before
sending. Results go to `data/sepolia_txs.csv`, `data/sepolia_batch.csv`,
`data/sepolia_meta.json` and `tables/sepolia.tex`. To try it without spending
anything, point it at a local node:
`anvil --port 8547` and
`ANVIL_KEY=<Anvil key above> python scripts/sepolia_run.py --rpc-url http://127.0.0.1:8547 --private-key-env ANVIL_KEY --chain-id 31337 --out-dir /tmp/sepolia-test`;
every difference is then zero.

Sepolia has run the Glamsterdam upgrade since 6 October 2026, which changes
gas costs (new storage slots and contract code cost more, the base cost of a
transaction less), so Sepolia gas is not expected to match Anvil's `prague`
numbers or current mainnet.

## Third-party code

| Component                                                                  | Version | Licence | Used for                     |
|----------------------------------------------------------------------------|---------|---------|------------------------------|
| [OpenZeppelin Contracts](https://github.com/OpenZeppelin/openzeppelin-contracts) | 5.6.1   | MIT     | `MerkleProof`, `ECDSA`, `EIP712` |
| [forge-std](https://github.com/foundry-rs/forge-std)                      | 1.17.0  | MIT / Apache-2.0 | Foundry test helpers |
| [PyCryptodome](https://www.pycryptodome.org/)                              | 3.23.0  | BSD-2 / Public domain | Keccak-256 in Python |
| [Qwen2.5-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct) | rev. `989aa79` | Apache-2.0 | LLM outputs for the experiments (weights not in the repo) |
| [PyTorch](https://pytorch.org) and [Transformers](https://github.com/huggingface/transformers) | 2.15.0, 5.24.0 | BSD-3, Apache-2.0 | Running the model (`requirements-llm.txt`) |

Their licence files are kept in `lib/` and in the installed packages. All
other code in this repository is ours.

## Licence

MIT, see `LICENSE`.
