# PeerPay

Pay for Solana tokens with a card. PeerPay is a Solana escrow: a seller locks tokens in a program-owned account at a fixed price in USDC, and a buyer pays either from a wallet or by card through Stripe. A card payment is proven on-chain with a signed attestation, so the buyer can pay by card instead of in USDC.

**2nd place, CoinW x Superteam UAE side track, Solana Renaissance Hackathon 2024.** Built by a team of three as the Turbin3 capstone. Ernest Mkrtchyan: idea, architecture, and lead development of the backend and the Anchor program.

## How it works

The Anchor program (`escrow/programs/mm_escrow`, program ID `5RwVJFUYq1aTBtivpHDt6cPdHQPJcS82tx3FsGnQQ3vD` on localnet and devnet) has three instructions:

- `initialize`: the seller deposits tokens into an escrow account owned by the program, with a price in USDC.
- `accept`: releases tokens to the buyer. A wallet payment transfers the USDC to the seller in the same instruction. For a card payment, the transaction carries an Ed25519 signature instruction from PeerPay's signing authority just before `accept`; the program reads it through the instructions sysvar, checks the signer and the paid amount, and releases the tokens without an on-chain payment.
- `cancel`: the seller takes back the remaining tokens and closes the escrow.

The Next.js app (`frontend/`) handles the wallet connection, Stripe Checkout and the signed attestation.

## Run it

The program, on a local validator (Anchor 0.29):

```bash
cd escrow
yarn install
anchor test
```

The app, on devnet with Stripe in test mode:

```bash
cd frontend
cp .env.example .env   # Stripe test keys and the devnet program ID
npm install
npm run dev
```

## Follow-on

Peer Guard applied the same card-to-Solana flow to NFT minting through Metaplex Candy Machine: [mpl-candy-machine-peerguard](https://github.com/e-mk/mpl-candy-machine-peerguard).

## License

Apache-2.0. See [LICENSE](LICENSE).

## Security note

PeerPay is a hackathon prototype that runs on Solana devnet with Stripe in test mode. To keep the demo self-contained, the escrow's signing authority is a keypair committed in this repo (`escrow/tests/key.json`, `frontend/src/key.json`), and the payment attestation is signed in the browser. These keys are public: never send funds to them or reuse them. A production version would sign payment attestations on a server and keep the authority key and the Stripe secret out of the client.
