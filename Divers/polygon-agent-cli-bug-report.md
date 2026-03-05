# Bug Report: `send-native --broadcast` fails with "Request aborted" (Sequence relayer gas simulation)

**CLI version:** `@polygonlabs/agent-cli@0.2.2`  
**Node version:** v22.22.0  
**OS:** Linux (Ubuntu, AWS)  
**Chain:** Polygon Mainnet (chainId 137)  
**Date:** 2026-03-05

---

## Summary

After successfully creating a smart contract wallet and funding it with 0.5 POL, attempting to send native POL using `send-native --broadcast` consistently fails with a Sequence relayer error during gas simulation.

## Steps to Reproduce

```bash
# 1. Run setup (works fine)
npx @polygonlabs/agent-cli setup

# 2. Create wallet and approve via browser link (works fine)
npx @polygonlabs/agent-cli wallet create

# 3. Check balance (works fine — shows 0.5 POL)
npx @polygonlabs/agent-cli balances

# 4. Attempt to send native POL (FAILS)
npx @polygonlabs/agent-cli send-native \
  --to 0x16f2F4c7fd7AD0781a98b1b7D8ACF7fbfF0933bf \
  --amount 0.3 \
  --broadcast
```

## Error Output

```
RpcRelayer.feeOptions failed: Aborted: Request aborted
{
  "ok": false,
  "error": "Transaction failed: Request aborted",
  "cause": "unable to get fee options: gas usage simulation failed: 0x7f6b0bb1..."
}
```

Full error code: `1005`, status: `400`

## Dry Run

The dry run (without `--broadcast`) succeeds and returns a valid transaction object:

```json
{
  "ok": true,
  "dryRun": true,
  "walletAddress": "0x779560988ef176d8e4d9e3dfff6678474eebbcb4",
  "transactions": [
    {
      "to": "0xABAAd93EeE2a569cF0632f39B10A9f5D734777ca",
      "value": "300000000000000000",
      "data": "0x98f850f1..."
    }
  ]
}
```

## `--direct` Flag

Using `--direct` (bypass ValueForwarder) gives a different error:

```
"error": "Transaction failed: Transaction failed building: No signer supported for call."
```

## Additional Info

- Wallet address: `0x779560988ef176d8e4d9e3dfff6678474eebbcb4` (Sequence smart contract wallet)
- EOA address: `0x96E478B165405145Db94ba9D09910a3f83e17fb9`
- The wallet has 0.5 POL balance (confirmed via `balances` command)
- The wallet was freshly created — this may be a **counterfactual wallet** that hasn't been deployed on-chain yet, which could be causing the gas simulation to fail at the relayer level
- The relayer endpoint used: `0x0000000000006Ac72ed1d192fa28f0058D3F8806`

## Hypothesis

The Sequence smart contract wallet may not be deployed on-chain yet (counterfactual). The relayer's gas simulation fails because it cannot simulate a transaction from an undeployed contract address. The `wallet create` + approval flow may need to trigger an on-chain deployment before token transfers are possible.

## Expected Behavior

`send-native --broadcast` should successfully relay the transaction, deploying the wallet contract if needed and sending 0.3 POL to the recipient.

---

*Reported via Polygon Agent CLI skill on OpenClaw*

---

## Full Debug Logs (`POLYGON_AGENT_DEBUG_FETCH=1`)

### Key Finding

The `fetch-debug.log` reveals the exact failure point at the Sequence relayer:

```
← 400 POST https://polygon-relayer.sequence.app/rpc/Relayer/SendMetaTxn
{
  "error": "Aborted",
  "code": 1005,
  "msg": "relayer: Request aborted, traceId: 019cbfcf-b48f-7b18-9be7-7a5e6654fa4a",
  "cause": "failed to relay transaction: Aborted 1005: Request aborted: refusing to dispatch: SimulationFailed 3006: Simulation failed: jsonrpc error 3: execution reverted",
  "status": 400
}
```

**Trace ID for Sequence team:** `019cbfcf-b48f-7b18-9be7-7a5e6654fa4a`

### Wallet Not Deployed On-Chain

`eth_getCode` for wallet address `0x779560988ef176d8e4d9e3dfff6678474eebbcb4` returns `0x` (empty), confirming the wallet contract is **not yet deployed** on Polygon mainnet. The relayer's simulation reverts (`execution reverted`) when attempting the meta-transaction through the GuestModule/factory.

### Sequence of API Calls

1. ✅ `keymachine.sequence.app` — Session config, signing all successful
2. ✅ `guard.sequence.app` — Guard signing successful
3. ✅ `nodes.sequence.app/polygon` — RPC calls successful (returns `0x` for wallet code — **undeployed**)
4. ❌ `polygon-relayer.sequence.app/rpc/Relayer/SendMetaTxn` — **FAILS with simulation revert**

### Deploy Hash

```
deployHash: 0x0ed7c38f524943abbafc4d71eb4add36099b1c901b7d417c9fa305bec7c9d487
factory: 0x00000000000018A77519fcCCa060c2537c9D6d3F
guestModule: 0x0000000000006Ac72ed1d192fa28f0058D3F8806
```

### Conclusion

The Sequence relayer (`polygon-relayer.sequence.app`) rejects the meta-transaction for a **counterfactual (undeployed) wallet** with `execution reverted` during simulation. The wallet approval flow via `wallet create` does not trigger on-chain deployment. A deployment transaction needs to either:
- Be explicitly triggered before `send-native` works, OR
- Be bundled into the first meta-transaction by the relayer (which appears to be failing)

The `traceId: 019cbfcf-b48f-7b18-9be7-7a5e6654fa4a` should help the Sequence/Polygon team pinpoint the simulation failure server-side.
