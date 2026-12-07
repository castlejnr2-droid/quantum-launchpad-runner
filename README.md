# quantum-launchpad-runner

Generated build output only: the browser runner used to deploy and prove
Quantum Launchpad contracts on **testnets**, plus the compiler input used to
verify them on block explorers. No keys, no secrets.

- `ql-runner.js` — viem + WOTS+ signer + compiled contract bytecode/ABIs. In the page,
  the temporary deployer key and test vault seed are generated locally and never leave it.
- `std-input.json` — Solidity standard-JSON input (solc 0.8.28, optimizer 200, cancun).
