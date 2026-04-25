# Receiver Contract Verification

Bytecode verification proof for the `Receiver` contract deployed from Vitalik Buterin's testing address.

- **Contract address**: `0x117a8de20576b2fb2582ac100dbe26c2a462a39f`
- **Deployed**: Block 2,533,760 (October 30, 2016)
- **Compiler**: solc 0.3.6 (no optimizer)
- **Verification**: Exact bytecode match

## Source

`Receiver.sol` compiles exactly to the on-chain runtime bytecode using solc 0.3.6 with no optimization.

```
solc --bin-runtime Receiver.sol
```

Expected runtime hex: `60606040523615600d57600d565b604a5b7fa8142743f8f70a4c26f3691cf4ed59718381fb2f18070ec52be1f1022d855557346040518082815260200191505060405180910390a15b565b00`

## Part of [Ethereum History](https://ethereumhistory.com)
