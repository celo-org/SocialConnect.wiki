Most of these pages live on:
- the official Celo documentation site: [docs.celo.org](https://docs.celo.org/)
- or in markdown format on Github: [celo-org/docs](https://github.com/celo-org/docs)

But to start completing the content and aggregating pages, some will be linked here:

- General overview: 
  - Discovery: https://docs.celo.org/celo-codebase/protocol/identity
  - Pin Encrypted Account recovery: https://docs.celo.org/celo-codebase/protocol/identity/encrypted-cloud-backup
- Dashboards:
  - [ ] Add Metabase link for validators
  - [Celo Attestations Contract](https://makerdojo.io/dashboards/4-celo-attestations-contract?p_date=2022-03-01&p_rolling_window_in_days=7)
  - [Cumulative Attestation Issuer Trends](https://makerdojo.io/dashboards/8-cumulative-attestation-issuer-trends?p_from=2022-03-01&p_to=2022-04-18)
  - [Individual Issuer Performance](https://makerdojo.io/dashboards/12-individual-issuer-performance?p_issuer=90b056B00952d71bC7866c067b49f5b062098ac9&p_since=2022-03-01)
  - [Attestation Trends for Identifier](https://makerdojo.io/dashboards/7-attestation-trends-for-identifier?p_identifier=fffe06057a4f25718d812c54b925ea1911d18009952fb4caf5b795907b5b7d92)
  - [Attestation Trends for Identifier](https://makerdojo.io/dashboards/7-attestation-trends-for-identifier?p_identifier=fffe06057a4f25718d812c54b925ea1911d18009952fb4caf5b795907b5b7d92)
  - [SMS Volume (WIP)](https://makerdojo.io/dashboards/26-sms-volume?p_from_date=2020-05-01&p_interval=week&p_to_date=d_now)
  - [ ] Add dashboard with validator up time (error counts etc)
- Smart contracts: [contracts/identity](https://github.com/celo-org/celo-monorepo/tree/6b6ce69fde8f4868b54abd8dd267e5313c3ddedd/packages/protocol/contracts/identity)
  - Attestation.sol: ?
  - Escrow.sol: https://docs.celo.org/celo-codebase/protocol/transactions/escrow 
  - Random.sol: https://docs.celo.org/celo-codebase/protocol/identity/randomness
  - Smart contract based accounts: https://docs.celo.org/celo-codebase/protocol/identity/smart-contract-accounts (add accounts.sol?)
- Clients:
  - Attestation Service
  - ODIS
    - Explainer video: "[Celo Tech Talks Part 10 - Keeping Phone Numbers Private](https://www.youtube.com/watch?v=zxYyneRDOZk&list=PLsQbsop73cfG9JJQvUC7UscbiYpTX14Pw)"
    - Explainer video: "[Celo Connect 2022 - Sneak Peek Account Recovery](https://www.youtube.com/watch?v=RWoMQH7tOZg)"
  - Komenci
    - Explainer video: "[Celo Tech Talks Part 13 - Feeless Onboarding](https://www.youtube.com/watch?v=uX70_mXl7Zc&list=PLsQbsop73cfGmUdABArPaXagPB2EpBkNc&index=15)"
- SDKs
  - Contractkit (smart contract wrappers)
  - @celo/identity
  - [celo-org/celo-poprf-rs](https://github.com/celo-org/celo-poprf-rs) (used for pin encrypted account recovery)
- Tutorials: 
  - Github: [critesjosh/register-number](https://github.com/critesjosh/register-number)
- Open source implementations: 
  - Valora (add link)
  - Kaala lookup (private repo?)
- Celo Improvement Proposals (CIPs):
  - CIP3: [Identity Claims and Metadata](https://github.com/celo-org/celo-proposals/blob/master/CIPs/cip-0003.md)
  - CIP8: [Expand Metadata to general off-chain storage](https://github.com/celo-org/celo-proposals/blob/master/CIPs/cip-0008.md) (relates to "[Stokado](https://github.com/celo-org/stokado)", a service used by Valora)
    - Explainer video: "[Celo Tech Talks CIP-8](https://www.youtube.com/watch?v=9Z7rLS228hA&list=PLsQbsop73cfGmUdABArPaXagPB2EpBkNc&index=21)"
  - CIP40: [Extension to ODIS for Password Hashing](https://github.com/celo-org/celo-proposals/blob/master/CIPs/cip-0040.md)
- Celo Governance Proposals (CGPs):
  - (Add CGP that released core contracts with proxies)
  - CGP14: [Distribute CELO to cUSD holders](https://github.com/celo-org/governance/blob/aa2d83c62b0acb188c9a7807fff8ebe933dc6929/CGPs/cgp-0014.md) (different from [Valora's supercharge rewards](https://valoraapp.com/blog/supercharge-your-crypto-wallet))

