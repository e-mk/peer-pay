# PEER PAY

Fiat payment connector to Solana that allows user to interact with Web3 protocols and on chain programs by paying with modern payment systems such as Stripe.

## Security note

PeerPay is a hackathon prototype that runs on Solana devnet with Stripe in test mode. To keep the demo self-contained, the escrow's signing authority is a keypair committed in this repo (`escrow/tests/key.json`, `frontend/src/key.json`), and the payment attestation is signed in the browser. These keys are public: never send funds to them or reuse them. A production version would sign payment attestations on a server and keep the authority key and the Stripe secret out of the client.
