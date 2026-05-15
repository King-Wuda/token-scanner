# Audits in the last 12 months — protocols launched on or after 2024-01-01

Source window: audits published 2025-05-15 .. 2026-05-15.
Launch filter: protocol's earliest DeFiLlama listing is on/after 2024-01-01,
OR the protocol is not on DeFiLlama (unmatched → kept by default).

## Counts

- **Kept:** 448 rows (audits of protocols launched on/after 2024-01-01, OR unmatched/unknown launch date)
- **Dropped:** 79 (matched to a DeFiLlama protocol listed before 2024-01-01)
- **Excluded:** 42 (audit subject is not a standalone protocol — Coinbase services, OZ internal infra, SSO recovery circuits, etc.)

Dropped and excluded sets live in `recent_audits_dropped.csv` and `recent_audits_excluded.csv` for inspection.

## Summary by firm

| Firm | # kept |
|---|---|
| Cantina | 107 |
| OpenZeppelin | 73 |
| Pashov (team) | 51 |
| Shieldify | 50 |
| Trail of Bits | 46 |
| PeckShield | 32 |
| Code4rena | 25 |
| Sherlock | 24 |
| Spearbit | 17 |
| Halborn (partial) | 12 |
| TrustSec | 11 |

## Cantina (107)

| Date | Protocol | Launch | Match | Report | Token |
|---|---|---|---|---|---|
| 2025-07-01 | AfiUSD | — | unmatched | [link](https://cantina.xyz/portfolio/49c4ad16-2ab3-49f0-bcee-356ebf628020) | — |
| 2025-07-01 | Bitcorn OFT | — | unmatched | [link](https://cantina.xyz/portfolio/1a3ab3aa-1e77-4660-b105-88ddc53e6273) | [cg-ambig](https://www.coingecko.com/en/coins/bitcorn-3) |
| 2025-07-01 | Centrifuge v3 | — | unmatched | [link](https://cantina.xyz/portfolio/5feee047-ded1-4e15-b3a8-0e05afa62ddb) | [cg-exact](https://www.coingecko.com/en/coins/centrifuge-2) |
| 2025-07-01 | Ceres Farm Contracts | — | unmatched | [link](https://cantina.xyz/portfolio/7074be22-4184-4167-8bdd-1d17a9ddc277) | [dexscreener](https://dexscreener.com/xrpl/4641524D00000000000000000000000000000000.rPrAEfVATUNDTJm9CUa8tYeD7oJrVdEGhU_XRP) |
| 2025-07-01 | Grove ALM Controller | — | unmatched | [link](https://cantina.xyz/portfolio/ded4cf4d-3b73-4d95-867b-f3c9d6854ba8) | [dexscreener](https://dexscreener.com/bsc/0xe9276911409E427A305b7bCD2F204AFd71026aF8) |
| 2025-07-01 | Hyperware DAO | — | unmatched | [link](https://cantina.xyz/portfolio/01f172b1-5271-461b-8d59-1cc36fc06963) | [cg-exact](https://www.coingecko.com/en/coins/hyperware) |
| 2025-07-01 | Lockstake | — | unmatched | [link](https://cantina.xyz/portfolio/8ffe50ae-0723-4c8e-b6da-d445e7245502) | — |
| 2025-07-01 | Puffer Preconf & Puffer Institutional | — | unmatched | [link](https://cantina.xyz/portfolio/ef68be82-674b-4138-8bc3-f8497c0d31c6) | [cg-ambig](https://www.coingecko.com/en/coins/puffer-finance) |
| 2025-07-01 | Sonic Airdrop Contracts | — | unmatched | [link](https://cantina.xyz/portfolio/80b2fc65-3c2e-4ae7-8e48-6383fa936e6d) | [defillama](https://www.coingecko.com/en/coins/sonic-3) |
| 2025-07-01 | Sorella Angstrom | — | unmatched | [link](https://cantina.xyz/portfolio/39f1c6a9-dbd5-4322-b6a3-84b794b97cb8) | — |
| 2025-07-01 | Spark ALM Controller | — | unmatched | [link](https://cantina.xyz/portfolio/95632465-f6a2-43c2-8729-d26a718e6b9a) | [cg-ambig](https://www.coingecko.com/en/coins/spark-2) |
| 2025-07-01 | infiniFi Pendle SY | — | unmatched | [link](https://cantina.xyz/portfolio/20adfb8c-2f42-4c24-a4fc-c64ecaf7ac25) | [dexscreener](https://dexscreener.com/solana/3qi2X7fhLdHJth5pcewL7jRit2xgJ7pRw8dGrJFZSWA1) |
| 2025-07-01 | stUSDS | — | unmatched | [link](https://cantina.xyz/portfolio/66addc07-d452-474e-8f5c-bb054786fb3b) | [dexscreener](https://dexscreener.com/ethereum/0x2C7C98A3b1582D83c43987202aEFf638312478aE) |
| 2025-08-01 | Aztec Soulbound | — | unmatched | [link](https://cantina.xyz/portfolio/57eaf415-fb41-47f3-b505-9885c6352f3f) | [cg-ambig](https://www.coingecko.com/en/coins/aztec) |
| 2025-08-01 | Base Flywheel | — | unmatched | [link](https://cantina.xyz/portfolio/16309ff0-1ca7-4608-a545-15fe4a23ed1d) | [cg-ambig](https://www.coingecko.com/en/coins/base) |
| 2025-08-01 | Byzantine | — | unmatched | [link](https://cantina.xyz/portfolio/ad2e1dfe-4ff7-4bcb-891d-243efd67f19f) | — |
| 2025-08-01 | Euler Swap | 2024-08-26 | alias | [link](https://cantina.xyz/portfolio/4d5eb288-58fa-40b8-8fa1-d75fd699ae46) | [cg-exact](https://www.coingecko.com/en/coins/euler) |
| 2025-08-01 | Foresight Contracts | — | unmatched | [link](https://cantina.xyz/portfolio/42a58a50-ba1b-4c5e-9c84-eb2bd9bf48a7) | [dexscreener](https://dexscreener.com/base/0xae308077cee6e68e01791266fe933e5ac7b99307dd2b5238b2a3180fcea53c56) |
| 2025-08-01 | Grove Gov & Xchain Helpers | — | unmatched | [link](https://cantina.xyz/portfolio/0d005ddb-8cfb-475d-a9c0-555e589d61d7) | — |
| 2025-08-01 | Impossible Cloud Network | — | unmatched | [link](https://cantina.xyz/portfolio/254216a6-420e-459b-a746-464d1fa2c986) | [dexscreener](https://dexscreener.com/ethereum/0x1279DbDCedcb38f8aB21cAC4b83051a814E2D748) |
| 2025-08-01 | Kintsu | 2025-11-24 | alias | [link](https://cantina.xyz/portfolio/04916c2e-2f69-4b46-8f03-8e00a86165a7) | [dexscreener](https://dexscreener.com/hyperevm/0xb25e6AbcF24cB05A220BF7f7422396ec2488Bad2) |
| 2025-08-01 | LytPool | — | unmatched | [link](https://cantina.xyz/portfolio/967eeb2b-b6f6-4b17-b819-9bfb450876ca) | — |
| 2025-08-01 | Multiliquid | — | unmatched | [link](https://cantina.xyz/portfolio/de0e4ef0-6817-40b5-9c4f-1fc9f6cc9249) | — |
| 2025-08-01 | Sky Spark ALM Controller | — | unmatched | [link](https://cantina.xyz/portfolio/288f500d-3cd1-43af-9690-7690273f3e80) | [cg-ambig](https://www.coingecko.com/en/coins/sky) |
| 2025-08-01 | Stryke | — | unmatched | [link](https://cantina.xyz/portfolio/dbf6e640-3450-4cf9-80c8-afdae99d6ea8) | [cg-exact](https://www.coingecko.com/en/coins/stryke) |
| 2025-08-01 | infiniFi PR 187 | — | unmatched | [link](https://cantina.xyz/portfolio/7c5ef910-f0e8-4b2e-844d-5595623dce11) | — |
| 2025-09-01 | Aztec: Barretenberg Proof System | — | unmatched | [link](https://cantina.xyz/portfolio/e7c7e651-d2b0-448c-9ef7-24bcd3d63892) | [cg-ambig](https://www.coingecko.com/en/coins/aztec) |
| 2025-09-01 | Coinbase Flywheel | — | unmatched | [link](https://cantina.xyz/portfolio/9bd16b85-57fc-4acf-849b-a54b8850cd91) | — |
| 2025-09-01 | Eco: Permit3 PR 28 & PR 37 | — | unmatched | [link](https://cantina.xyz/portfolio/b7028f2d-f92c-4ba6-afe8-1dd87e88bcb4) | [cg-ambig](https://www.coingecko.com/en/coins/fantom-eco-2) |
| 2025-09-01 | Kintsu: Monad Contracts Core | 2025-11-24 | alias | [link](https://cantina.xyz/portfolio/64a13fad-8b9f-4453-aa23-de92ba8621a4) | [dexscreener](https://dexscreener.com/hyperevm/0xb25e6AbcF24cB05A220BF7f7422396ec2488Bad2) |
| 2025-09-01 | Lockstake: Sky Max Price Oracle | — | unmatched | [link](https://cantina.xyz/portfolio/35ee06af-bd53-4a6a-98f3-787a034ef6d7) | — |
| 2025-09-01 | MegaETH: salt | — | unmatched | [link](https://cantina.xyz/portfolio/ae2c1943-6120-450e-922e-a1e4de600768) | [cg-exact](https://www.coingecko.com/en/coins/megaeth) |
| 2025-09-01 | Panoptic: MultiToken Merkle Distributor | 2024-12-20 | prefix | [link](https://cantina.xyz/portfolio/e3bd3b17-f13a-4b0d-b929-19bf3266c9ce) | — |
| 2025-09-01 | Revert: Lending Protocol | — | unmatched | [link](https://cantina.xyz/portfolio/cfb5a6a0-0061-4f14-ab5a-195ed6b7816d) | — |
| 2025-09-01 | Silo Finance: Dynamic Kink Model | — | unmatched | [link](https://cantina.xyz/portfolio/01da8f41-fa9f-4239-95f5-52d05cd34b8c) | [cg-exact](https://www.coingecko.com/en/coins/silo-finance-2) |
| 2025-09-01 | Solo Labs: AEGIS DFM | — | unmatched | [link](https://cantina.xyz/portfolio/e15f0c14-288f-4dc2-b1cc-ddfa35d2f609) | [cg-ambig](https://www.coingecko.com/en/coins/solomon) |
| 2025-09-01 | WalletConnect Contracts | — | unmatched | [link](https://cantina.xyz/portfolio/09371d95-209c-4640-b6e1-8273ed489dca) | [dexscreener](https://dexscreener.com/ethereum/0xACA2B308B46B6Fdf9A85BF1ECe7D5B19c98EaA6c) |
| 2025-09-01 | XSY: UTYAsyncVault | 2025-09-16 | exact | [link](https://cantina.xyz/portfolio/87d2bbe5-f6fa-4f69-ab34-f08395ccb63b) | [defillama](https://www.coingecko.com/en/coins/unity-2) |
| 2025-09-01 | Zora: Coinbase Creator Coin | — | unmatched | [link](https://cantina.xyz/portfolio/4a4949a8-ac9f-4391-b014-84a4850e1e8d) | [cg-ambig](https://www.coingecko.com/en/coins/zora) |
| 2025-09-01 | infiniFi PR 209 | — | unmatched | [link](https://cantina.xyz/portfolio/1631a0cb-cb52-4e89-9087-fb92e42b4bd5) | [dexscreener](https://dexscreener.com/pulsechain/0x697D419070b4FF3C9E1c0EE42E6b70E8761C2000) |
| 2025-10-01 | Abraxas MintHub | — | unmatched | [link](https://cantina.xyz/portfolio/be15a789-e084-4bd9-873a-01c2d824bbe1) | [dexscreener](https://dexscreener.com/solana/FJDMbwMaDheXusPNP5F8GZUQUAdVue1uKDwjkpXHdLEF) |
| 2025-10-01 | Aragon: Katana | — | unmatched | [link](https://cantina.xyz/portfolio/83c52210-6fff-4675-b8bf-a5e4d88d1fac) | [defillama](https://www.coingecko.com/en/coins/aragon) |
| 2025-10-01 | Capricorn pAMM | — | unmatched | [link](https://cantina.xyz/portfolio/fb079d70-4178-4a53-ac8a-88174dcff12b) | [cg-ambig](https://www.coingecko.com/en/coins/capricorn-2) |
| 2025-10-01 | DSS Flappers | — | unmatched | [link](https://cantina.xyz/portfolio/5b73b044-4a1d-41ed-9e95-ab58809b8792) | [cg-exact](https://www.coingecko.com/en/coins/defi-shopping-stake) |
| 2025-10-01 | Definitive Finance: Edge Token | — | unmatched | [link](https://cantina.xyz/portfolio/45498141-2cf0-4c48-acc1-50bbaddb204a) | [defillama](https://www.coingecko.com/en/coins/definitive) |
| 2025-10-01 | Euler PR111 | — | unmatched | [link](https://cantina.xyz/portfolio/f145854a-327f-4f2c-a8bf-f61f95ae23dd) | [cg-exact](https://www.coingecko.com/en/coins/euler) |
| 2025-10-01 | Infrared: Operations & Future Vaults | 2025-02-13 | alias | [link](https://cantina.xyz/portfolio/dea3d8ab-95f0-48e1-9897-aec798bc94f1) | [defillama](https://www.coingecko.com/en/coins/infrared-finance) |
| 2025-10-01 | Liminal Contracts | — | unmatched | [link](https://cantina.xyz/portfolio/ff700249-ee2f-4149-993d-93b110f3ae2e) | [cg-exact](https://www.coingecko.com/en/coins/liminal-spaces) |
| 2025-10-01 | Magma: Monad Liquid Staking | 2025-02-13 | exact | [link](https://cantina.xyz/portfolio/f923f9cf-313a-40d7-a0fa-02906300c173) | [cg-exact](https://www.coingecko.com/en/coins/magma-finance) |
| 2025-10-01 | Monad: Distribution Escrow | — | unmatched | [link](https://cantina.xyz/portfolio/749c4d66-7c6f-40d7-b94a-713e97acfedc) | [defillama](https://www.coingecko.com/en/coins/monad) |
| 2025-10-01 | Optimism u17 | — | unmatched | [link](https://cantina.xyz/portfolio/53bcd754-afa1-4ce9-81be-d8c2f94496d6) | [cg-exact](https://www.coingecko.com/en/coins/optimism) |
| 2025-10-01 | Sentient Labs: Merkle Staking & Treasury | — | unmatched | [link](https://cantina.xyz/portfolio/dde97ecc-68f8-48aa-b1cc-3d38ad9693e4) | [cg-exact](https://www.coingecko.com/en/coins/sentient) |
| 2025-10-01 | Tadle v3 Sandbox | — | unmatched | [link](https://cantina.xyz/portfolio/ce7893fe-e354-476f-8384-d1d24a5c3eaa) | — |
| 2025-10-01 | WH LZ Migration | — | unmatched | [link](https://cantina.xyz/portfolio/d65ef1bd-8c28-4d34-ab77-06a042128045) | — |
| 2025-10-01 | infiniFi PR 228 | — | unmatched | [link](https://cantina.xyz/portfolio/e6a0c02c-b177-4c51-8483-8fe34f27b6a6) | — |
| 2025-10-01 | infiniFi PR 233 | — | unmatched | [link](https://cantina.xyz/portfolio/9d70cee6-2412-4f2a-80aa-c013bd11c036) | [dexscreener](https://dexscreener.com/pulsechain/0xFB2f9Fc252913619C2e89Ee82D516E5233E9EDcC) |
| 2025-11-01 | Alto Money v1 | — | unmatched | [link](https://cantina.xyz/portfolio/599fb4a7-3bc3-4c0b-84c3-90ae115a4d24) | [dexscreener](https://dexscreener.com/bsc/0x56CA2f2e1CCA2e57B3A4FC522aE8F69Fb003Ed87) |
| 2025-11-01 | Concrete Finance: Earn v2 Core | — | unmatched | [link](https://cantina.xyz/portfolio/a2f10547-e4df-4281-a733-df5200da0be5) | — |
| 2025-11-01 | Eco PR 347 | — | unmatched | [link](https://cantina.xyz/portfolio/d17e7cf6-d4ea-491d-9f24-9a370110c880) | [cg-ambig](https://www.coingecko.com/en/coins/fantom-eco-2) |
| 2025-11-01 | Euler Rescue Strategy | — | unmatched | [link](https://cantina.xyz/portfolio/e77dbffc-abd5-46d6-9367-48fec99e0ab2) | [cg-exact](https://www.coingecko.com/en/coins/euler) |
| 2025-11-01 | Fastlane: LST Protocol | — | unmatched | [link](https://cantina.xyz/portfolio/a7106cff-0d45-4610-b137-ed6aa56d7058) | [dexscreener](https://dexscreener.com/base/0x4971a357efee1ce4fa3de8a1ddc3774614f63439a4bae163cba5c4c9274ac47d) |
| 2025-11-01 | Fluent: base & rwasm | — | unmatched | [link](https://cantina.xyz/portfolio/8ca11230-5592-46d2-80ea-60316c4bb45e) | [cg-exact](https://www.coingecko.com/en/coins/fluent-network) |
| 2025-11-01 | MegaETH: MegaSaleRefund | — | unmatched | [link](https://cantina.xyz/portfolio/250f0fa5-f920-4815-a0f1-20a1a1f8ec52) | [cg-exact](https://www.coingecko.com/en/coins/megaeth) |
| 2025-11-01 | Morpho Vault v2 & Blue IRM | — | unmatched | [link](https://cantina.xyz/portfolio/441ca6b5-6cd9-42b6-991f-58c57b773559) | [cg-ambig](https://www.coingecko.com/en/coins/morpho) |
| 2025-11-01 | Multiliquid V2 | — | unmatched | [link](https://cantina.xyz/portfolio/92ee7667-c017-46fa-8882-416862c1365b) | — |
| 2025-11-01 | Multiliquid: Solana Swap | — | unmatched | [link](https://cantina.xyz/portfolio/63d6ef1f-0177-4bc7-85db-6619951fee43) | — |
| 2025-11-01 | Ondo Finance | — | unmatched | [link](https://cantina.xyz/portfolio/c75dbb8b-225e-469a-b2d4-82673414cacf) | [cg-ambig](https://www.coingecko.com/en/coins/ondo-finance) |
| 2025-11-01 | Ondo: GM Solana | — | unmatched | [link](https://cantina.xyz/portfolio/c87e6cc2-6fa2-430b-bd7e-44f8505e50c7) | [cg-ambig](https://www.coingecko.com/en/coins/ondo-finance) |
| 2025-11-01 | Optimism PBC U18 | — | unmatched | [link](https://cantina.xyz/portfolio/a3951992-e67f-4492-ab04-71910e6c9d08) | [cg-exact](https://www.coingecko.com/en/coins/optimism) |
| 2025-11-01 | Polystream Vault | — | unmatched | [link](https://cantina.xyz/portfolio/a8c6f5cc-46ac-4c1f-a56d-3bf7938ed8fb) | [dexscreener](https://dexscreener.com/solana/Mr8yroJ1BPeWvupdh76yAsuJGJsSZSRUDXGypS4nsET) |
| 2025-11-01 | Steakhouse: Leveraged Lending ERC4626 | 2025-05-20 | prefix | [link](https://cantina.xyz/portfolio/72386eb5-5b22-4f7f-b2c0-f0556904d95d) | [dexscreener](https://dexscreener.com/cronos/0x0A7A29A0dF6F2442e6270dc63DbA4dB8242fB616) |
| 2025-11-01 | Tea.xyz: Tea Token | — | unmatched | [link](https://cantina.xyz/portfolio/6260e88d-659c-480b-b044-ccbd67823709) | — |
| 2025-11-01 | Yield.xyz Pentest | — | unmatched | [link](https://cantina.xyz/portfolio/dfcdd2bf-738e-4873-b6bc-9b3181785803) | — |
| 2025-11-01 | infiniFi PR 224 | — | unmatched | [link](https://cantina.xyz/portfolio/2a2026d0-0cea-4406-baac-0e1ee0ac1f66) | — |
| 2025-12-01 | Base Bridge Referral Fees | — | unmatched | [link](https://cantina.xyz/portfolio/962c9882-52f6-48df-8542-f3d0e976e26f) | [cg-ambig](https://www.coingecko.com/en/coins/base) |
| 2025-12-01 | Byzantine Finance: Atlas.sol | — | unmatched | [link](https://cantina.xyz/portfolio/15622f1f-a685-470c-8e00-65cb32aee15b) | — |
| 2025-12-01 | Ondo Finance | — | unmatched | [link](https://cantina.xyz/portfolio/830db1ad-f012-4a34-9858-74b0fc41d61a) | [cg-ambig](https://www.coingecko.com/en/coins/ondo-finance) |
| 2026-01-01 | Aztec: Hatch | — | unmatched | [link](https://cantina.xyz/portfolio/25bf31ce-e541-4afb-a8e3-8f35f54b4070) | [cg-ambig](https://www.coingecko.com/en/coins/aztec) |
| 2026-01-01 | Crown: BRL | — | unmatched | [link](https://cantina.xyz/portfolio/989019f8-3558-4dd5-96a3-e63a5d008a8d) | [cg-ambig](https://www.coingecko.com/en/coins/crown-by-third-time-games) |
| 2026-01-01 | Eco PR 354 | — | unmatched | [link](https://cantina.xyz/portfolio/e0efda63-8201-4e4c-85ad-a59ec7941980) | [cg-ambig](https://www.coingecko.com/en/coins/fantom-eco-2) |
| 2026-01-01 | Fastlane: LST Protocol 2 | — | unmatched | [link](https://cantina.xyz/portfolio/160972ee-353d-4d2d-867e-8c5d5e5074c5) | [dexscreener](https://dexscreener.com/base/0x4971a357efee1ce4fa3de8a1ddc3774614f63439a4bae163cba5c4c9274ac47d) |
| 2026-01-01 | Kinetiq: kntq | 2025-07-17 | prefix | [link](https://cantina.xyz/portfolio/6d49799e-fca6-444a-9e5c-5a60d99a2ae2) | [cg-exact](https://www.coingecko.com/en/coins/kinetiq) |
| 2026-01-01 | Lista DAO: Moolah | — | unmatched | [link](https://cantina.xyz/portfolio/951d175e-edf0-45c1-85f2-59b83fba8a2e) | [cg-exact](https://www.coingecko.com/en/coins/lista) |
| 2026-01-01 | Multiliquid: TreasuryDelegate | — | unmatched | [link](https://cantina.xyz/portfolio/1de176c6-a27e-46ee-bd9d-5d76d961cc71) | — |
| 2026-01-01 | Numo | — | unmatched | [link](https://cantina.xyz/portfolio/97e80133-5adf-4e25-9ba7-272234d9ed69) | [dexscreener](https://dexscreener.com/solana/2ur2GZKShAp8xJ33QSs7C5ZUTD9mRjVrgwoHR2Q7T1Sv) |
| 2026-01-01 | Ondo PR 520 | — | unmatched | [link](https://cantina.xyz/portfolio/01a610fd-6038-49da-92ad-97e8afc7eee6) | [cg-ambig](https://www.coingecko.com/en/coins/ondo-finance) |
| 2026-01-01 | OpenVM v1.5.0 | — | unmatched | [link](https://cantina.xyz/portfolio/11eee3de-aa50-41bb-b1df-46de0814fa06) | — |
| 2026-01-01 | PRXVT: Staking | — | unmatched | [link](https://cantina.xyz/portfolio/7c8b1bac-bc71-46cb-8711-05f7666ecf47) | [cg-exact](https://www.coingecko.com/en/coins/prxvt-by-virtuals) |
| 2026-01-01 | Plether | — | unmatched | [link](https://cantina.xyz/portfolio/f69a1fe4-bbc0-4754-bab8-c1e137f11e3f) | — |
| 2026-01-01 | Solomon Labs | — | unmatched | [link](https://cantina.xyz/portfolio/52ab8842-25b0-4434-8de0-8c5654ce1735) | [cg-exact](https://www.coingecko.com/en/coins/solomon) |
| 2026-01-01 | Turtle Club Protocol | — | unmatched | [link](https://cantina.xyz/portfolio/b6f4bbfb-c703-44dd-981e-31994f86c475) | [cg-ambig](https://www.coingecko.com/en/coins/turtle-2) |
| 2026-01-01 | Yield.xyz: Allocatorvaultv3 | — | unmatched | [link](https://cantina.xyz/portfolio/23cf9f2f-5430-4007-9594-3b70ca4b471b) | — |
| 2026-02-01 | Clove | — | unmatched | [link](https://cantina.xyz/portfolio/da0684f2-5455-4212-b2ba-52a977e65c87) | [dexscreener](https://dexscreener.com/cronos/0xf89E1751A2757a5c6716f3332208622A71100F44) |
| 2026-02-01 | Coinbase x402 | — | unmatched | [link](https://cantina.xyz/portfolio/a0823732-a094-404d-8364-56380cda636e) | [dexscreener](https://dexscreener.com/base/0x9fdfb407dfd7d44e2b23bc06bebbc67dc6edf83933bdef0c4659ac9ff8683a96) |
| 2026-02-01 | Cow Protocol | — | unmatched | [link](https://cantina.xyz/portfolio/3a215124-897a-4b76-b373-20160e51d4b4) | [cg-exact](https://www.coingecko.com/en/coins/cow-protocol) |
| 2026-02-01 | Hydrogen Labs: Liquid Staking | — | unmatched | [link](https://cantina.xyz/portfolio/97b7a988-b9b4-4487-a551-4d8e3ce308c3) | [dexscreener](https://dexscreener.com/solana/3wxhFgvVYGStoQj3XvMArNQF66WamWcVy4EgwBJfK1bM) |
| 2026-02-01 | Hyperware fixes | — | unmatched | [link](https://cantina.xyz/portfolio/af7ca90b-b234-4ea7-ac3e-fa761997f14d) | [cg-exact](https://www.coingecko.com/en/coins/hyperware) |
| 2026-02-01 | Lista DAO | — | unmatched | [link](https://cantina.xyz/portfolio/4b8103a7-c893-4f01-b9df-22cab3506776) | [cg-exact](https://www.coingecko.com/en/coins/lista) |
| 2026-02-01 | RISE: RISEx Contracts | — | unmatched | [link](https://cantina.xyz/portfolio/06b29dbd-9629-4a2a-96d3-97538a1e7721) | [cg-ambig](https://www.coingecko.com/en/coins/everrise) |
| 2026-02-01 | Sky PAS | — | unmatched | [link](https://cantina.xyz/portfolio/cc1f6638-17a2-4a22-bdcb-695d933d00a8) | [cg-ambig](https://www.coingecko.com/en/coins/sky) |
| 2026-03-01 | 3F: Grunt | — | unmatched | [link](https://cantina.xyz/portfolio/a2361ff7-b6de-473e-b7af-d4700b6dbd78) | — |
| 2026-03-01 | Coinshift: Chainlink Integration | — | unmatched | [link](https://cantina.xyz/portfolio/a4e0b662-3c32-4b98-8282-f7623abb1684) | — |
| 2026-03-01 | Solana Foundation: Multi Delegator | — | unmatched | [link](https://cantina.xyz/portfolio/222c7f72-fe62-48e0-b24e-cbf467276dab) | [defillama](https://www.coingecko.com/en/coins/solana) |
| 2026-03-01 | Sprinter Credit | — | unmatched | [link](https://cantina.xyz/portfolio/2a4c73be-7566-4d0b-af12-d94a037c4b01) | [dexscreener](https://dexscreener.com/bsc/0x6827c3AFd4801a05D1d67a5C2f6Eb133ED713Aa7) |
| 2026-04-01 | Eco Routes SVM | — | unmatched | [link](https://cantina.xyz/portfolio/c9f7110b-c112-4568-871f-9852ffbe1251) | [cg-ambig](https://www.coingecko.com/en/coins/fantom-eco-2) |
| 2026-04-01 | Sunrisedotdev: Settlementsale | — | unmatched | [link](https://cantina.xyz/portfolio/3ac4f595-baf3-4c8d-8a62-fb6fac4ed4cc) | — |
| 2026-05-01 | Sky OFT: Cross-chain Governance Payloads | — | unmatched | [link](https://cantina.xyz/portfolio/5900a399-ec2e-4e3c-aa9f-54b0a110b5c5) | [cg-ambig](https://www.coingecko.com/en/coins/sky) |

## Code4rena (25)

| Date | Protocol | Launch | Match | Report | Token |
|---|---|---|---|---|---|
| 2025-06-01 | panoptic | 2024-12-20 | prefix | [link](https://github.com/code-423n4/2025-06-panoptic) | — |
| 2025-07-01 | gte-clob | — | unmatched | [link](https://github.com/code-423n4/2025-07-gte-clob) | [dexscreener](https://dexscreener.com/bsc/0xD3C89638536E4be97f1918d3f17cc14910d51009) |
| 2025-08-01 | flare | — | unmatched | [link](https://github.com/code-423n4/2025-08-flare) | [defillama](https://www.coingecko.com/en/coins/flare-networks) |
| 2025-08-01 | gte-perps | — | unmatched | [link](https://github.com/code-423n4/2025-08-gte-perps) | [dexscreener](https://dexscreener.com/bsc/0xD3C89638536E4be97f1918d3f17cc14910d51009) |
| 2025-08-01 | morpheus | 2024-05-01 | prefix | [link](https://github.com/code-423n4/2025-08-morpheus) | [cg-exact](https://www.coingecko.com/en/coins/morpheus) |
| 2025-08-01 | solana-foundation | 2024-05-15 | exact | [link](https://github.com/code-423n4/2025-08-solana-foundation) | [defillama](https://www.coingecko.com/en/coins/solana) |
| 2025-09-01 | monad | — | unmatched | [link](https://github.com/code-423n4/2025-09-monad) | [defillama](https://www.coingecko.com/en/coins/monad) |
| 2025-09-01 | succinct | — | unmatched | [link](https://github.com/code-423n4/2025-09-succinct) | [cg-exact](https://www.coingecko.com/en/coins/succinct) |
| 2025-10-01 | covenant | 2026-05-14 | exact | [link](https://github.com/code-423n4/2025-10-covenant) | [dexscreener](https://dexscreener.com/solana/4sF3sXJh4yEr3Gn58dgBFfG2Y4grUtvxLMJao9oCSRew) |
| 2025-10-01 | hybra-finance | — | unmatched | [link](https://github.com/code-423n4/2025-10-hybra-finance) | — |
| 2025-10-01 | reflector | — | unmatched | [link](https://github.com/code-423n4/2025-10-reflector) | [dexscreener](https://dexscreener.com/bsc/0x27D0Ed8b4139e531245beeFCB7974c2E1CD3dBBf) |
| 2025-10-01 | sequence | — | unmatched | [link](https://github.com/code-423n4/2025-10-sequence) | [dexscreener](https://dexscreener.com/solana/8i1tSN99qFW33nSXBKMRg121j8sQ9owfmGYi5VL2kqYi) |
| 2025-11-01 | brix-money | — | unmatched | [link](https://github.com/code-423n4/2025-11-brix-money) | [cg-ambig](https://www.coingecko.com/en/coins/brix-gaming) |
| 2025-11-01 | garden | 2024-02-01 | exact | [link](https://github.com/code-423n4/2025-11-garden) | [cg-exact](https://www.coingecko.com/en/coins/garden-2) |
| 2025-11-01 | megapot | — | unmatched | [link](https://github.com/code-423n4/2025-11-megapot) | — |
| 2025-11-01 | sequence | — | unmatched | [link](https://github.com/code-423n4/2025-11-sequence) | [dexscreener](https://dexscreener.com/solana/8i1tSN99qFW33nSXBKMRg121j8sQ9owfmGYi5VL2kqYi) |
| 2025-11-01 | sukukfi | — | unmatched | [link](https://github.com/code-423n4/2025-11-sukukfi) | — |
| 2025-11-01 | swafe | — | unmatched | [link](https://github.com/code-423n4/2025-11-swafe) | — |
| 2025-12-01 | panoptic | 2024-12-20 | prefix | [link](https://github.com/code-423n4/2025-12-panoptic) | — |
| 2025-12-01 | rujira | — | unmatched | [link](https://github.com/code-423n4/2025-12-rujira) | [cg-exact](https://www.coingecko.com/en/coins/rujira) |
| 2026-01-01 | olas | — | unmatched | [link](https://github.com/code-423n4/2026-01-olas) | [cg-exact](https://www.coingecko.com/en/coins/autonolas) |
| 2026-02-01 | injective | — | unmatched | [link](https://github.com/code-423n4/2026-02-injective) | [cg-exact](https://www.coingecko.com/en/coins/injective-protocol) |
| 2026-03-01 | intuition | 2024-08-31 | exact | [link](https://github.com/code-423n4/2026-03-intuition) | [defillama](https://www.coingecko.com/en/coins/intuition) |
| 2026-04-01 | k2 | — | unmatched | [link](https://github.com/code-423n4/2026-04-k2) | — |
| 2026-04-01 | monetrix | — | unmatched | [link](https://github.com/code-423n4/2026-04-monetrix) | [dexscreener](https://dexscreener.com/solana/5fy8LoxZhW8TpWzWmm5s73B3XBr7VfmNAR2tnxLjReBN) |

## Halborn (partial) (12)

| Date | Protocol | Launch | Match | Report | Token |
|---|---|---|---|---|---|
| 2025-07-07 | IP.World: Core V2 | — | unmatched | [link](https://www.halborn.com/audits/ipworld/core-v2-017af0) | — |
| 2025-10-10 | Snag: Airdrop V2 | — | unmatched | [link](https://www.halborn.com/audits/snag-solutions/smart-contract-assessment-df7b98) | — |
| 2025-10-16 | Blueprint Finance: Glow Margin Vaults | — | unmatched | [link](https://www.halborn.com/audits/blueprint-finance/glow-margin-vaults-790a49) | [cg-exact](https://www.coingecko.com/en/coins/blueprint-2) |
| 2025-11-06 | LucidLabs: Lucid Contracts | — | unmatched | [link](https://www.halborn.com/audits/lucidlabs/lucid-contracts-49109f) | — |
| 2025-12-05 | Billions: Token | — | unmatched | [link](https://www.halborn.com/audits/billions/billions-token-7661d8) | [dexscreener](https://dexscreener.com/ethereum/0x6c3Ee52FB35A6B4799973659B1440E91afBFE804) |
| 2026-01-09 | Kickoff.fun: Protocol Contracts | — | unmatched | [link](https://www.halborn.com/audits/kickofffun/kickoff-protocol-contracts-b5f786) | — |
| 2026-01-20 | HSuite: HBAR Suite | — | unmatched | [link](https://www.halborn.com/audits/hsuite/hbar-suite-fd72f2) | [cg-exact](https://www.coingecko.com/en/coins/hsuite) |
| 2026-02-03 | Trace Finance: BRLT EVM | — | unmatched | [link](https://www.halborn.com/audits/trace-finance/brlt-evm-d07c9f) | — |
| 2026-02-09 | Xyber: Sale Solana Program | — | unmatched | [link](https://www.halborn.com/audits/xyber/xyber-sale-solana-program-c09ec9) | — |
| 2026-02-11 | KickOff.fun: Smart Contract Assessment | — | unmatched | [link](https://www.halborn.com/audits/kickofffun/smart-contract-assessment-b6a722) | — |
| 2026-02-17 | Ern: Smart Contract Assessment | — | unmatched | [link](https://www.halborn.com/audits/ern/smart-contract-assessment-e853f5) | [cg-ambig](https://www.coingecko.com/en/coins/ethernity-chain) |
| 2026-03-19 | Billions: Staking Rewards | — | unmatched | [link](https://www.halborn.com/audits/billions/staking-rewards-2c6ee6) | [dexscreener](https://dexscreener.com/ethereum/0x6c3Ee52FB35A6B4799973659B1440E91afBFE804) |

## OpenZeppelin (73)

| Date | Protocol | Launch | Match | Report | Token |
|---|---|---|---|---|---|
| 2025-05-15 | Matter Labs Guardian Recovery | — | unmatched | [link](https://www.openzeppelin.com/news/matter-labs-guardian-recovery-validator-audit) | [dexscreener](https://dexscreener.com/bsc/0xfC84B031a5221CED00b6470744aF5e5dA5710dDC) |
| 2025-06-27 | Stylus Contracts v0.2.0 | — | unmatched | [link](https://www.openzeppelin.com/news/stylus-contracts-library-v0.2.0-audit) | [dexscreener](https://dexscreener.com/base/0xae308077cee6e68e01791266fe933e5ac7b99307dd2b5238b2a3180fcea53c56) |
| 2025-07-03 | Across Protocol OFT | — | unmatched | [link](https://www.openzeppelin.com/news/across-protocol-oft-integration-differential-audit) | [defillama](https://www.coingecko.com/en/coins/across-protocol) |
| 2025-07-03 | Periphery Changes | — | unmatched | [link](https://www.openzeppelin.com/news/periphery-changes-audit) | — |
| 2025-07-10 | Oxorio SAMM Module | — | unmatched | [link](https://www.openzeppelin.com/news/oxorio-samm-module-audit-1) | [dexscreener](https://dexscreener.com/solana/DvfvrrbmuHXEVYJcan4RVADaTPMa1uwiGcCSEHr9gg6v) |
| 2025-07-10 | Stellar Contracts v0.3.0-rc.2 | — | unmatched | [link](https://www.openzeppelin.com/news/stellar-contracts-library-v0.3.0-rc.2-audit) | [cg-exact](https://www.coingecko.com/en/coins/stellar) |
| 2025-07-16 | Uniswap Hooks v1.1.0 RC 1 | — | unmatched | [link](https://www.openzeppelin.com/news/openzeppelin-uniswap-hooks-v1.1.0-rc-1-audit) | [cg-exact](https://www.coingecko.com/en/coins/uniswap) |
| 2025-07-16 | Uniswap Hooks v1.1.0 RC 2 | — | unmatched | [link](https://www.openzeppelin.com/news/openzeppelin-uniswap-hooks-v1.1.0-rc-2-audit) | [cg-exact](https://www.coingecko.com/en/coins/uniswap) |
| 2025-07-21 | 1inch Protocol Fee | — | unmatched | [link](https://www.openzeppelin.com/news/1inch-protocol-fee-audit) | [defillama](https://www.coingecko.com/en/coins/1inch) |
| 2025-07-21 | Fusion Swap for Solana | — | unmatched | [link](https://www.openzeppelin.com/news/fusion-swap-for-solana-audit) | [cg-exact](https://www.coingecko.com/en/coins/fsn) |
| 2025-07-24 | CapyFi | 2024-08-16 | exact | [link](https://www.openzeppelin.com/news/capyfi-audit) | — |
| 2025-07-28 | Crown BRL Stablecoin | — | unmatched | [link](https://www.openzeppelin.com/news/crown-brl-stablecoin-audit) | [cg-ambig](https://www.coingecko.com/en/coins/crown-by-third-time-games) |
| 2025-08-04 | f(x) v2 | — | unmatched | [link](https://www.openzeppelin.com/news/fx-v2-audit) | [cg-exact](https://www.coingecko.com/en/coins/f) |
| 2025-08-05 | Fiamma Bridge | — | unmatched | [link](https://www.openzeppelin.com/news/fiamma-bridge-audit) | — |
| 2025-08-26 | Managed Optimistic Oracle | — | unmatched | [link](https://www.openzeppelin.com/news/managed-optimistic-oracle-audit) | [dexscreener](https://dexscreener.com/solana/CSRJSQ5daTA9sehZAboPQYAJqbptJgzQ2e7aGduWzQ8U) |
| 2025-08-27 | USDT0 Polygon Integration | — | unmatched | [link](https://www.openzeppelin.com/news/usdt0-polygon-integration-audit) | [cg-ambig](https://www.coingecko.com/en/coins/usdt0) |
| 2025-09-03 | Linea TGE | — | unmatched | [link](https://www.openzeppelin.com/news/linea-tge-audit) | [cg-ambig](https://www.coingecko.com/en/coins/linea) |
| 2025-09-08 | ZEROBASE Token | — | unmatched | [link](https://www.openzeppelin.com/news/zerobase-token-audit) | [cg-exact](https://www.coingecko.com/en/coins/zerobase) |
| 2025-09-08 | ZKsync V29 Release | — | unmatched | [link](https://www.openzeppelin.com/news/matterlabs-v.29-release-audit) | [cg-exact](https://www.coingecko.com/en/coins/zksync) |
| 2025-09-24 | Interactive Sigma Proofs PoC | — | unmatched | [link](https://www.openzeppelin.com/news/interactive-sigma-proofs-and-fiat-shamir-transformation-proof-of-concept-implementation-audit) | [dexscreener](https://dexscreener.com/solana/424kbbJyt6VkSn7GeKT9Vh5yetuTR1sbeyoya2nmBJpw) |
| 2025-09-30 | Vesu V2 Differential | — | unmatched | [link](https://www.openzeppelin.com/news/vesu-v2-differential-audit) | [dexscreener](https://dexscreener.com/solana/A6KHMiFzn9AM7VKBtVP4fZNY9bCo2jP63R9dphaW1vrq) |
| 2025-10-01 | Anvil Protocol Diff | — | unmatched | [link](https://www.openzeppelin.com/news/anvil-protocol-diff-audit) | [defillama](https://www.coingecko.com/en/coins/anvil) |
| 2025-10-01 | Spline | — | unmatched | [link](https://www.openzeppelin.com/news/spline-audit) | — |
| 2025-10-09 | ADI Token | — | unmatched | [link](https://www.openzeppelin.com/news/adi-token-audit) | [cg-ambig](https://www.coingecko.com/en/coins/adi-token) |
| 2025-10-13 | Very Liquid Vaults | — | unmatched | [link](https://www.openzeppelin.com/news/very-liquid-vaults-audit) | [dexscreener](https://dexscreener.com/solana/Hv7KcoMceKmk4AQdTRHq2XwdEMCLabGsR99RwiMdGcha) |
| 2025-10-15 | 1inch Cross-Chain Swap V1.1.0 | — | unmatched | [link](https://www.openzeppelin.com/news/1inch-cross-chain-swap-v1.1.0-audit) | [defillama](https://www.coingecko.com/en/coins/1inch) |
| 2025-10-15 | ZKsync OS | — | unmatched | [link](https://www.openzeppelin.com/news/zksync-os-audit) | [cg-exact](https://www.coingecko.com/en/coins/zksync) |
| 2025-10-16 | Jovay Rollup Contracts | — | unmatched | [link](https://www.openzeppelin.com/news/jovay-rollup-contracts-audit) | [dexscreener](https://dexscreener.com/base/0x30aad5f8aeb29c16dea99a4655f3f36cac15c3030ea46a09fe0d1c8e00bc141d) |
| 2025-10-16 | Jovay Sequencer | — | unmatched | [link](https://www.openzeppelin.com/news/jovay-sequencer-system-contracts-audit) | — |
| 2025-10-16 | Jovay TEE Verifier | — | unmatched | [link](https://www.openzeppelin.com/news/jovay-tee-verifier-audit) | [dexscreener](https://dexscreener.com/solana/BkH9pkZTGYpByKXqEAvYiHpXKPnAQp5ZHCugUQR9Kr7J) |
| 2025-10-21 | Eclipse Solidity Bridge | — | unmatched | [link](https://www.openzeppelin.com/news/eclipse-solidity-bridge-audit) | [cg-exact](https://www.coingecko.com/en/coins/eclipse-3) |
| 2025-10-24 | 9Lives CPMM | — | unmatched | [link](https://www.openzeppelin.com/news/9lives-cpmm-audit) | — |
| 2025-10-30 | tGBP | — | unmatched | [link](https://www.openzeppelin.com/news/tgbp-audit) | [cg-exact](https://www.coingecko.com/en/coins/tokenised-gbp) |
| 2025-11-03 | Everdawn USDT0 ERC-7802 | — | unmatched | [link](https://www.openzeppelin.com/news/everdawn-usdt0-erc-7802-upgrade-audit) | — |
| 2025-11-03 | OneSig | — | unmatched | [link](https://www.openzeppelin.com/news/onesig-audit) | — |
| 2025-11-03 | OneSig Phase 2 | — | unmatched | [link](https://www.openzeppelin.com/news/onesig-audit-1) | — |
| 2025-11-03 | USDT0 Child Token | — | unmatched | [link](https://www.openzeppelin.com/news/usdt0-child-token-audit) | [cg-ambig](https://www.coingecko.com/en/coins/usdt0) |
| 2025-11-03 | USDT0 Transaction Helper | — | unmatched | [link](https://www.openzeppelin.com/news/usdt0-transaction-helper-audit) | [cg-ambig](https://www.coingecko.com/en/coins/usdt0) |
| 2025-11-03 | XAUt0 TON OFT | — | unmatched | [link](https://www.openzeppelin.com/news/xaut0-ton-oft-audit) | [cg-exact](https://www.coingecko.com/en/coins/tether-gold-tokens) |
| 2025-11-04 | Linea Burn Mechanism | — | unmatched | [link](https://www.openzeppelin.com/news/linea-burn-mechanism-audit) | [cg-ambig](https://www.coingecko.com/en/coins/linea) |
| 2025-11-10 | BARD Token | — | unmatched | [link](https://www.openzeppelin.com/news/bard-token-audit) | [cg-exact](https://www.coingecko.com/en/coins/lombard-protocol) |
| 2025-11-10 | BridgeV2 | — | unmatched | [link](https://www.openzeppelin.com/news/bridgev2-audit) | — |
| 2025-11-10 | Katana Integration | — | unmatched | [link](https://www.openzeppelin.com/news/katana-integration-audit) | [cg-exact](https://www.coingecko.com/en/coins/katana-network-token) |
| 2025-11-10 | Lombard | 2024-09-04 | prefix | [link](https://www.openzeppelin.com/news/lombard-audit) | [cg-exact](https://www.coingecko.com/en/coins/lombard-protocol) |
| 2025-11-10 | Lombard GMP Contracts | — | unmatched | [link](https://www.openzeppelin.com/news/lombard-gmp-contracts-audit) | [cg-exact](https://www.coingecko.com/en/coins/lombard-protocol) |
| 2025-11-10 | Lombard Incremental Sui | — | unmatched | [link](https://www.openzeppelin.com/news/lombard-incremental-sui-and-blacklist-audit) | [cg-exact](https://www.coingecko.com/en/coins/lombard-protocol) |
| 2025-11-10 | Lombard Solana Integration | — | unmatched | [link](https://www.openzeppelin.com/news/lombard-solana-integration-audit) | [cg-exact](https://www.coingecko.com/en/coins/lombard-protocol) |
| 2025-11-10 | Starknet Integration | — | unmatched | [link](https://www.openzeppelin.com/news/starknet-integration-audit) | [cg-exact](https://www.coingecko.com/en/coins/starknet) |
| 2025-11-19 | Zisk Binary and Main Review | — | unmatched | [link](https://www.openzeppelin.com/news/zisk-binary-and-main-review) | [dexscreener](https://dexscreener.com/solana/Hbi14thnGfHncVpbdbKMzPgGg2UX5o8WWP2NYrSiaLTR) |
| 2025-11-27 | Zaiffer Token | — | unmatched | [link](https://www.openzeppelin.com/news/zaiffer-token-audit) | [dexscreener](https://dexscreener.com/bsc/0x05616b7B6Da03Fb4c773B76663816b360ccAEdE4) |
| 2025-12-12 | Sponsored CCTP from Solana | — | unmatched | [link](https://www.openzeppelin.com/news/sponsored-cctp-deposits-from-solana-audit) | [dexscreener](https://dexscreener.com/base/0x1131DB5977242a03eBeaD1aCD18F80A9A29e5922) |
| 2025-12-12 | Uniswap Calibur | — | unmatched | [link](https://www.openzeppelin.com/news/uniswap-calibur-audit) | [cg-exact](https://www.coingecko.com/en/coins/uniswap) |
| 2025-12-15 | Uniswap ERC20ETH | — | unmatched | [link](https://www.openzeppelin.com/news/uniswap-erc20eth-audit) | [cg-exact](https://www.coingecko.com/en/coins/uniswap) |
| 2025-12-31 | The Compact | — | unmatched | [link](https://www.openzeppelin.com/news/the-compact-audit) | [cg-ambig](https://www.coingecko.com/en/coins/thena) |
| 2025-12-31 | Uniswap The Compact Emissary | — | unmatched | [link](https://www.openzeppelin.com/news/uniswap-labs-the-compact-emissary-audit) | [cg-exact](https://www.coingecko.com/en/coins/uniswap) |
| 2025-12-31 | Uniswap The Compact Tribunal | — | unmatched | [link](https://www.openzeppelin.com/news/uniswap-labs-the-compact-tribunal-audit) | [cg-exact](https://www.coingecko.com/en/coins/uniswap) |
| 2026-01-09 | GnoSwap | — | unmatched | [link](https://www.openzeppelin.com/news/gnoswap-audit) | — |
| 2026-01-09 | GnoSwap Extended | — | unmatched | [link](https://www.openzeppelin.com/news/gnoswap-extended-audit) | [dexscreener](https://dexscreener.com/solana/EMyJ62GdJS1mv4HrUu7jkbwXqEsaZFTpecVjdfqjE8h3) |
| 2026-01-26 | Uniswap UNIfication Fees | — | unmatched | [link](https://www.openzeppelin.com/news/uniswap-labs-phoenix-fees-audit) | [cg-exact](https://www.coingecko.com/en/coins/uniswap) |
| 2026-01-26 | Uniswap UNIfication Fees Diff | — | unmatched | [link](https://www.openzeppelin.com/news/uniswap-labs-unification-fees-diff-audit) | [cg-exact](https://www.coingecko.com/en/coins/uniswap) |
| 2026-01-26 | Uniswap UNIfication UNIVesting | — | unmatched | [link](https://www.openzeppelin.com/news/uniswap-labs-unification-fees-univesting-audit) | [cg-exact](https://www.coingecko.com/en/coins/uniswap) |
| 2026-01-27 | Taiko Shasta Re-Audit | — | unmatched | [link](https://www.openzeppelin.com/news/taiko-shasta-protocol-re-audit) | [cg-ambig](https://www.coingecko.com/en/coins/taiko) |
| 2026-01-29 | Taiko Shasta Protocol | — | unmatched | [link](https://www.openzeppelin.com/news/taiko-shasta-protocol-audit) | [cg-ambig](https://www.coingecko.com/en/coins/taiko) |
| 2026-02-09 | Across Protocol ERC-3009 | — | unmatched | [link](https://www.openzeppelin.com/news/across-protocol-erc-3009-and-deterministic-depositids-audit) | [defillama](https://www.coingecko.com/en/coins/across-protocol) |
| 2026-03-02 | UMA and Across Incremental | — | unmatched | [link](https://www.openzeppelin.com/news/uma-and-across-incremental-audit) | [cg-ambig](https://www.coingecko.com/en/coins/uma) |
| 2026-03-18 | Zama Confidential Contracts 0.3.0 | — | unmatched | [link](https://www.openzeppelin.com/news/zama-confidential-contracts-0.3.0-release-audit) | [defillama](https://www.coingecko.com/en/coins/zama) |
| 2026-03-18 | Zama Confidential Fungible Token | — | unmatched | [link](https://www.openzeppelin.com/news/zama-confidential-fungible-token-audit) | [defillama](https://www.coingecko.com/en/coins/zama) |
| 2026-03-18 | Zama Confidential Vesting & Voting | — | unmatched | [link](https://www.openzeppelin.com/news/zama-confidential-vesting-wallet-and-voting-audit) | [defillama](https://www.coingecko.com/en/coins/zama) |
| 2026-04-07 | Sunnyside Labs PrivacyBoost | — | unmatched | [link](https://www.openzeppelin.com/news/sunnyside-labs-privacyboost-audit) | [dexscreener](https://dexscreener.com/bsc/0x52A499d86a824CF7cA5A5F964226066b825FDbD6) |
| 2026-04-28 | Stellar Contracts RC v0.7.0 | — | unmatched | [link](https://www.openzeppelin.com/news/stellar-contracts-rc-v0.7.0-audit) | [cg-exact](https://www.coingecko.com/en/coins/stellar) |
| 2026-05-07 | Token Operations FHE Contracts | — | unmatched | [link](https://www.openzeppelin.com/news/token-operations-fhe-contracts-audit) | [cg-ambig](https://www.coingecko.com/en/coins/token) |
| 2026-05-08 | Yearly Allowance Contract | — | unmatched | [link](https://www.openzeppelin.com/news/yearly-allowance-contract-audit) | [dexscreener](https://dexscreener.com/pulsechain/0xcE1e9B9eaFeA6f0D97B01ea524c15b13ce5A21Bc) |
| 2026-05-14 | Hidden Syscalls on Solana | — | unmatched | [link](https://www.openzeppelin.com/news/hidden-syscalls-on-solana) | [dexscreener](https://dexscreener.com/solana/2rwDLQw9oFL3unRfXiDqvw5WDrCbFczLU1MNqxU1hr7c) |

## Pashov (team) (51)

| Date | Protocol | Launch | Match | Report | Token |
|---|---|---|---|---|---|
| 2025-05-16 | Blueberry | 2024-01-30 | exact | [link](https://github.com/pashov/audits/blob/master/team/md/Blueberry-security-review_2025-05-16.md) | [defillama](https://www.coingecko.com/en/coins/blueberry) |
| 2025-05-24 | Itos | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/Itos-security-review_2025-05-24.md) | [dexscreener](https://dexscreener.com/solana/Hp53XEtt4S8SvPCXarsLSdGfZBuUr5mMmZmX2DRNXQKp) |
| 2025-05-31 | DefiApp | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/DefiApp-security-review_2025-05-31.md) | [defillama](https://www.coingecko.com/en/coins/home) |
| 2025-06-03 | Hyperstable | 2025-05-16 | prefix | [link](https://github.com/pashov/audits/blob/master/team/md/Hyperstable-security-review_2025-06-03.md) | [cg-exact](https://www.coingecko.com/en/coins/peg) |
| 2025-06-05 | AgoraAccessControl | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/AgoraAccessControl-security-review_2025-06-05.md) | — |
| 2025-06-05 | AgoraStableSwap | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/AgoraStableSwap-security-review_2025-06-05.md) | — |
| 2025-06-12 | KittenSwap | 2025-03-08 | prefix | [link](https://github.com/pashov/audits/blob/master/team/md/KittenSwap-security-review_2025-06-12.md) | [cg-exact](https://www.coingecko.com/en/coins/kittenswap) |
| 2025-06-17 | Initia | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/Initia-security-review_2025-06-17.md) | [defillama](https://www.coingecko.com/en/coins/initia) |
| 2025-06-24 | Hyperbloom | 2025-07-24 | exact | [link](https://github.com/pashov/audits/blob/master/team/md/Hyperbloom-security-review_2025-06-24.md) | — |
| 2025-06-26 | Pump | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/Pump-security-review_2025-06-26.md) | [cg-ambig](https://www.coingecko.com/en/coins/pump) |
| 2025-06-28 | Gatekeeper | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/Gatekeeper-security-review_2025-06-28.md) | [dexscreener](https://dexscreener.com/solana/4SW24uWNaQHUVgBNdWFqEjZ3rFSWoGjuVkQ9Pq7MPnH9) |
| 2025-06-30 | Ouroboros | 2025-05-20 | prefix | [link](https://github.com/pashov/audits/blob/master/team/md/Ouroboros-security-review_2025-06-30.md) | [cg-exact](https://www.coingecko.com/en/coins/ouroboros-2) |
| 2025-07-10 | Elytra | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/Elytra-security-review_2025-07-10.md) | [cg-ambig](https://www.coingecko.com/en/coins/elytra) |
| 2025-07-25 | EulerEarn | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/EulerEarn-security-review_2025-07-25.md) | — |
| 2025-07-25 | Resolv | 2025-01-23 | exact | [link](https://github.com/pashov/audits/blob/master/team/md/Resolv-security-review_2025-07-25.md) | [defillama](https://www.coingecko.com/en/coins/resolv) |
| 2025-07-27 | Elytra | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/Elytra-security-review_2025-07-27.md) | [cg-ambig](https://www.coingecko.com/en/coins/elytra) |
| 2025-07-29 | Nucleus | 2024-12-11 | exact | [link](https://github.com/pashov/audits/blob/master/team/md/Nucleus-security-review_2025-07-29.md) | — |
| 2025-07-31 | KittenSwap | 2025-03-08 | prefix | [link](https://github.com/pashov/audits/blob/master/team/md/KittenSwap-security-review_2025-07-31.md) | [cg-exact](https://www.coingecko.com/en/coins/kittenswap) |
| 2025-07-31 | Starknet | 2026-04-06 | prefix | [link](https://github.com/pashov/audits/blob/master/team/md/Starknet-security-review_2025-07-31.md) | [cg-exact](https://www.coingecko.com/en/coins/starknet) |
| 2025-08-07 | MCP | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/MCP-security-review_2025-08-07.md) | [cg-ambig](https://www.coingecko.com/en/coins/mcp-ai) |
| 2025-08-12 | RegnumAurum | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/RegnumAurum-security-review_2025-08-12.md) | — |
| 2025-08-17 | Elixir | 2024-09-12 | exact | [link](https://github.com/pashov/audits/blob/master/team/md/Elixir-security-review_2025-08-17.md) | [defillama](https://www.coingecko.com/en/coins/elixir-finance) |
| 2025-08-18 | Covenant | 2026-05-14 | exact | [link](https://github.com/pashov/audits/blob/master/team/md/Covenant-security-review_2025-08-18.md) | [dexscreener](https://dexscreener.com/solana/4sF3sXJh4yEr3Gn58dgBFfG2Y4grUtvxLMJao9oCSRew) |
| 2025-08-20 | RWf(x) | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/RWf(x)-security-review_2025-08-20.md) | — |
| 2025-08-22 | Ostium | 2024-07-27 | exact | [link](https://github.com/pashov/audits/blob/master/team/md/Ostium-security-review_2025-08-22.md) | [dexscreener](https://dexscreener.com/arbitrum/0x09e6a7aDfb8c06f22Adfefd872dE73059d955BE3) |
| 2025-08-27 | Funnel | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/Funnel-security-review_2025-08-27.md) | — |
| 2025-08-28 | YuzuUSD | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/YuzuUSD-security-review_2025-08-28.md) | [cg-exact](https://www.coingecko.com/en/coins/yuzu-usd) |
| 2025-09-03 | Hyperbeat | 2025-04-28 | prefix | [link](https://github.com/pashov/audits/blob/master/team/md/Hyperbeat-security-review_2025-09-03.md) | [dexscreener](https://dexscreener.com/optimism/0xE646314e7665f7A3D0BA413e069c2e1C1A404Fb2) |
| 2025-09-07 | Ostium | 2024-07-27 | exact | [link](https://github.com/pashov/audits/blob/master/team/md/Ostium-security-review_2025-09-07.md) | [dexscreener](https://dexscreener.com/arbitrum/0x09e6a7aDfb8c06f22Adfefd872dE73059d955BE3) |
| 2025-09-14 | Ostium | 2024-07-27 | exact | [link](https://github.com/pashov/audits/blob/master/team/md/Ostium-security-review_2025-09-14.md) | [dexscreener](https://dexscreener.com/arbitrum/0x09e6a7aDfb8c06f22Adfefd872dE73059d955BE3) |
| 2025-09-30 | Napier | 2024-07-02 | exact | [link](https://github.com/pashov/audits/blob/master/team/md/Napier-security-review_2025-09-30.md) | — |
| 2025-10-08 | Pump | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/Pump-security-review_2025-10-08.md) | [cg-ambig](https://www.coingecko.com/en/coins/pump) |
| 2025-10-13 | stHYPE | 2025-07-21 | exact | [link](https://github.com/pashov/audits/blob/master/team/md/stHYPE-security-review_2025-10-13.md) | [cg-exact](https://www.coingecko.com/en/coins/staked-hype) |
| 2025-10-18 | BOB-Staking | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/BOB-Staking-security-review_2025-10-18.md) | [cg-ambig](https://www.coingecko.com/en/coins/bob) |
| 2025-10-25 | Enclave | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/Enclave-security-review_2025-10-25.md) | [dexscreener](https://dexscreener.com/solana/3TKP7c8CZRRzSn7dh8Yc8LFEuytYCdYWMHxGwAVw4D92) |
| 2025-11-04 | WishWish | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/WishWish-security-review_2025-11-04.md) | — |
| 2025-11-10 | stHYPE | 2025-07-21 | exact | [link](https://github.com/pashov/audits/blob/master/team/md/stHYPE-security-review_2025-11-10.md) | [cg-exact](https://www.coingecko.com/en/coins/staked-hype) |
| 2025-11-11 | HYBUX | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/HYBUX-security-review_2025-11-11.md) | [cg-ambig](https://www.coingecko.com/en/coins/hybux) |
| 2025-11-21 | Hyperlend | 2025-03-22 | prefix | [link](https://github.com/pashov/audits/blob/master/team/md/Hyperlend-security-review_2025-11-21.md) | [cg-exact](https://www.coingecko.com/en/coins/hyperlend) |
| 2025-11-26 | Biconomy | 2024-09-06 | prefix | [link](https://github.com/pashov/audits/blob/master/team/md/Biconomy-security-review_2025-11-26.md) | [cg-exact](https://www.coingecko.com/en/coins/biconomy) |
| 2025-12-12 | AmpleEarn | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/AmpleEarn-security-review_2025-12-12.md) | — |
| 2025-12-15 | Bio | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/Bio-security-review_2025-12-15.md) | [cg-ambig](https://www.coingecko.com/en/coins/bio-protocol) |
| 2025-12-18 | TopStrike | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/TopStrike-security-review_2025-12-18.md) | — |
| 2026-01-04 | Trove | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/Trove-security-review_2026-01-04.md) | [cg-ambig](https://www.coingecko.com/en/coins/trove) |
| 2026-01-14 | YuzuUSD | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/YuzuUSD-security-review_2026-01-14.md) | [cg-exact](https://www.coingecko.com/en/coins/yuzu-usd) |
| 2026-01-26 | Hyperlend | 2025-03-22 | prefix | [link](https://github.com/pashov/audits/blob/master/team/md/Hyperlend-security-review_2026-01-26.md) | [cg-exact](https://www.coingecko.com/en/coins/hyperlend) |
| 2026-01-31 | Shred | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/Shred-security-review_2026-01-31.md) | [cg-exact](https://www.coingecko.com/en/coins/shredn) |
| 2026-02-06 | Napier | 2024-07-02 | exact | [link](https://github.com/pashov/audits/blob/master/team/md/Napier-security-review_2026-02-06.md) | — |
| 2026-03-19 | Theo | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/Theo-security-review_2026-03-19.md) | [dexscreener](https://dexscreener.com/base/0x0fbcaaf346e1b812a63b2cf196841ed7664ae1d4fa3e9fd93b29266801c15f44) |
| 2026-04-06 | Spicenet | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/Spicenet-security-review_2026-04-06.md) | — |
| 2026-04-30 | BNBChain | — | unmatched | [link](https://github.com/pashov/audits/blob/master/team/md/BNBChain-security-review_2026-04-30.md) | [dexscreener](https://dexscreener.com/bsc/0xe69A0eA53F7464349122B5c9848a27166F0eEe2f) |

## PeckShield (32)

| Date | Protocol | Launch | Match | Report | Token |
|---|---|---|---|---|---|
| 2025-05-20 | Palio | — | unmatched | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | [cg-exact](https://www.coingecko.com/en/coins/palio) |
| 2025-05-28 | Xterio-Staking | — | unmatched | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | [cg-exact](https://www.coingecko.com/en/coins/xterio) |
| 2025-06-05 | AIT | — | unmatched | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | [cg-ambig](https://www.coingecko.com/en/coins/aimalls) |
| 2025-06-05 | AsteroidX | — | unmatched | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | — |
| 2025-06-16 | ZKFI | — | unmatched | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | — |
| 2025-07-11 | SparkleX-Earning | 2025-07-24 | exact | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | — |
| 2025-07-14 | SparkleX-Farming | 2025-07-24 | exact | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | — |
| 2025-07-21 | Blackhole-AlgebraPools | 2025-07-14 | prefix | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | [cg-ambig](https://www.coingecko.com/en/coins/blackhole) |
| 2025-07-22 | HyperSwapX-V2/V3 | — | unmatched | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | — |
| 2025-07-25 | Hybra | — | unmatched | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | — |
| 2025-08-22 | XSwapRouter | — | unmatched | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | — |
| 2025-09-15 | NarwhalCasino | — | unmatched | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | — |
| 2025-09-17 | R2 | — | unmatched | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | — |
| 2025-09-18 | UNCXVesting | — | unmatched | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | — |
| 2025-09-26 | OnyxDAORegistry | — | unmatched | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | — |
| 2025-10-02 | Hybra-ve33 | — | unmatched | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | — |
| 2025-10-04 | SparkleX-UnisV3Strategy | 2025-07-24 | exact | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | — |
| 2025-10-10 | Orama | — | unmatched | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | [dexscreener](https://dexscreener.com/ethereum/0xa0366d70dab23ef4afc1d27c72d389068bfc89c2962a0084accd0c3b29431d7a) |
| 2025-10-14 | KOPs | — | unmatched | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | — |
| 2025-10-15 | BetterBank | 2025-08-20 | exact | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | — |
| 2025-10-21 | PRJX | — | unmatched | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | — |
| 2025-10-22 | Avix | — | unmatched | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | [dexscreener](https://dexscreener.com/ethereum/0x0e550eFde3E9875e05Be2d24b52DAD6Ce2155364) |
| 2025-10-22 | Hybra | — | unmatched | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | — |
| 2025-10-23 | AltixStaking | — | unmatched | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | — |
| 2025-11-21 | GCOW | — | unmatched | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | [dexscreener](https://dexscreener.com/bsc/0x3e2EF19AE4211C8808305306E84De715C636A137) |
| 2026-01-02 | AllDeFi | — | unmatched | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | — |
| 2026-03-10 | Thorswap-Migration | 2025-11-03 | exact | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | [defillama](https://www.coingecko.com/en/coins/thorswap) |
| 2026-03-28 | Glidr | — | unmatched | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | [cg-ambig](https://www.coingecko.com/en/coins/glidr) |
| 2026-03-28 | Melt | — | unmatched | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | [dexscreener](https://dexscreener.com/base/0x8fa9d073da7c2c1cd98877bc28c2e79cae721e1da44041d84dceff9b3c96a99f) |
| 2026-03-30 | AtomicaCore | — | unmatched | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | — |
| 2026-04-05 | Thorswap Migration | — | unmatched | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | [defillama](https://www.coingecko.com/en/coins/thorswap) |
| 2026-04-13 | Melt | — | unmatched | [link](https://github.com/peckshield/publications/tree/master/audit_reports) | [dexscreener](https://dexscreener.com/base/0x8fa9d073da7c2c1cd98877bc28c2e79cae721e1da44041d84dceff9b3c96a99f) |

## Sherlock (24)

| Date | Protocol | Launch | Match | Report | Token |
|---|---|---|---|---|---|
| 2025-05-29 | Native Smart Contract V2 | — | unmatched | [link](https://github.com/sherlock-protocol/sherlock-reports/blob/main/audits/2025.05.29%20-%20Final%20-%20Native%20Smart%20Contract%20V2%20Audit%20Report.pdf) | [cg-ambig](https://www.coingecko.com/en/coins/native-2) |
| 2025-06-05 | Seamless Protocol | — | unmatched | [link](https://github.com/sherlock-protocol/sherlock-reports/blob/main/audits/2025.06.05%20-%20Final%20-%20Seamless%20Protocol%20Collaborative%20Audit%20Report%201749131188.pdf) | [cg-exact](https://www.coingecko.com/en/coins/seamless-protocol) |
| 2025-06-27 | ApeBond | 2024-02-21 | prefix | [link](https://github.com/sherlock-protocol/sherlock-reports/blob/main/audits/2025.06.27%20-%20Final%20-%20ApeBond%20Collaborative%20Audit%20Report%201751030104.pdf) | [cg-exact](https://www.coingecko.com/en/coins/abond) |
| 2025-07-18 | Notional Exponent | 2026-01-28 | exact | [link](https://github.com/sherlock-protocol/sherlock-reports/blob/main/audits/2025.07.18%20-%20Final%20-%20Notional%20Exponent%20Audit%20Report.pdf) | [dexscreener](https://dexscreener.com/ethereum/0x5122E01D819E58BB2E22528c0D68D310f0AA6FD7) |
| 2025-08-14 | Malda | — | unmatched | [link](https://github.com/sherlock-protocol/sherlock-reports/blob/main/audits/2025.08.14%20-%20Final%20-%20Malda%20Audit%20Report.pdf) | — |
| 2025-08-15 | Highway | — | unmatched | [link](https://github.com/sherlock-protocol/sherlock-reports/blob/main/audits/2025.08.15%20-%20Final%20-%20Highway%20Collaborative%20Audit%20Report%201755278424.pdf) | [dexscreener](https://dexscreener.com/solana/5xWWerL2VFYoYfHwCUtfF97hqjBmtchQKAjqBBNhy8CS) |
| 2025-08-20 | Report - Hydrex | — | unmatched | [link](https://github.com/sherlock-protocol/sherlock-reports/blob/main/audits/2025.08.20%20-%20Final%20Report%20-%20Hydrex%20Collaborative%20Audit%20Report.pdf) | — |
| 2025-08-24 | Neutrl Protocol | — | unmatched | [link](https://github.com/sherlock-protocol/sherlock-reports/blob/main/audits/2025.08.24%20-%20Final%20-%20Neutrl%20Protocol%20Audit%20Report.pdf) | — |
| 2025-09-10 | Football.Fun | — | unmatched | [link](https://github.com/sherlock-protocol/sherlock-reports/blob/main/audits/2025.09.10%20-%20Final%20-%20Football.Fun%20Collaborative%20Audit%20Report%201757498747.pdf) | — |
| 2025-09-11 | USG - Tangent | — | unmatched | [link](https://github.com/sherlock-protocol/sherlock-reports/blob/main/audits/2025.09.11%20-%20Final%20-%20USG%20-%20Tangent%20Audit%20Report.pdf) | [dexscreener](https://dexscreener.com/ethereum/0x97BA10115da528c113462EDE9C20D7adc806D93f) |
| 2025-10-16 | Atleta Network | — | unmatched | [link](https://github.com/sherlock-protocol/sherlock-reports/blob/main/audits/2025.10.16%20-%20Final%20-%20Atleta%20Network%20Collaborative%20Audit%20Report.pdf) | — |
| 2025-10-31 | Vesu Vaults | — | unmatched | [link](https://github.com/sherlock-protocol/sherlock-reports/blob/main/audits/2025.10.31%20-%20Final%20-%20Vesu%20Vaults%20Collaborative%20Audit%20Report%201761914943.pdf) | [dexscreener](https://dexscreener.com/solana/7WwZwEr6UErTjsnnznqUtVJRi6BvGoj6vEsuMZkJi1oZ) |
| 2025-11-06 | Football.Fun | — | unmatched | [link](https://github.com/sherlock-protocol/sherlock-reports/blob/main/audits/2025.11.06%20-%20Final%20-%20Football.Fun%20Collaborative%20Audit%20Report%201762392691%20(1).pdf) | — |
| 2025-12-09 | Prodigy Finance | — | unmatched | [link](https://github.com/sherlock-protocol/sherlock-reports/blob/main/audits/2025.12.09%20-%20Final%20-%20Prodigy%20Finance%20Collaborative%20Audit%20Report%201765292688.pdf) | [dexscreener](https://dexscreener.com/base/0x1524a14C55f097bb54F0b24383f3ae3e3743804A) |
| 2025-12-10 | Vesu | 2024-07-12 | exact | [link](https://github.com/sherlock-protocol/sherlock-reports/blob/main/audits/2025.12.10%20-%20Final%20-%20Vesu%20Collaborative%20Audit%20Report%201765410223.pdf) | [dexscreener](https://dexscreener.com/solana/7WwZwEr6UErTjsnnznqUtVJRi6BvGoj6vEsuMZkJi1oZ) |
| 2025-12-16 | Fluent | — | unmatched | [link](https://github.com/sherlock-protocol/sherlock-reports/blob/main/audits/2025.12.16%20-%20Final%20-%20Fluent%20Collaborative%20Audit%20Report%201765847709.pdf) | [cg-exact](https://www.coingecko.com/en/coins/fluent-network) |
| 2026-01-21 | Atleta Network | — | unmatched | [link](https://github.com/sherlock-protocol/sherlock-reports/blob/main/audits/2026.01.21%20-%20Final%20-%20Atleta%20Network%20Collaborative%20Audit%20Report%201768993820.pdf) | — |
| 2026-01-23 | Nuva Labs | — | unmatched | [link](https://github.com/sherlock-protocol/sherlock-reports/blob/main/audits/2026.01.23%20-%20Final%20-%20Nuva%20Labs%20Collaborative%20Audit%20Report%201769163881.pdf) | [dexscreener](https://dexscreener.com/solana/3wxhFgvVYGStoQj3XvMArNQF66WamWcVy4EgwBJfK1bM) |
| 2026-02-03 | YieldFi | 2025-01-06 | exact | [link](https://github.com/sherlock-protocol/sherlock-reports/blob/main/audits/2026.02.03%20-%20Final%20-%20YieldFi%20Collaborative%20Audit%20Report%201770139561.pdf) | [dexscreener](https://dexscreener.com/bsc/0x638D8C329801F8eE1501AB352e0C8f9B660495d0) |
| 2026-02-10 | Tori Finance | — | unmatched | [link](https://github.com/sherlock-protocol/sherlock-reports/blob/main/audits/2026.02.10%20-%20Final%20-%20Tori%20Finance%20Collaborative%20Audit%20Report%201770734349.pdf) | [dexscreener](https://dexscreener.com/bsc/0x07278B6AD14f49499f4a25B850249E2C2206Ff07) |
| 2026-02-18 | Fluent | — | unmatched | [link](https://github.com/sherlock-protocol/sherlock-reports/blob/main/audits/2026.02.18%20-%20Final%20-%20Fluent%20Collaborative%20Audit%20Report%201771428647.pdf) | [cg-exact](https://www.coingecko.com/en/coins/fluent-network) |
| 2026-02-27 | EasyA Kickstart | 2026-05-01 | exact | [link](https://github.com/sherlock-protocol/sherlock-reports/blob/main/audits/2026.02.27%20-%20Final%20-%20EasyA%20Kickstart%20Collaborative%20Audit%20Report%201772158857.pdf) | [dexscreener](https://dexscreener.com/solana/27qb7nBLx1wBmTn7JFy9EmkcmXmFszp4AGEfBq7VwQ1v) |
| 2026-03-10 | veil.cash | 2025-04-30 | exact | [link](https://github.com/sherlock-protocol/sherlock-reports/blob/main/audits/2026.03.10%20-%20Final%20-%20veil.cash%20Collaborative%20Audit%20Report%201773152467.pdf) | [defillama](https://www.coingecko.com/en/coins/veil-token) |
| 2026-03-18 | Vesu | 2024-07-12 | exact | [link](https://github.com/sherlock-protocol/sherlock-reports/blob/main/audits/2026.03.18%20-%20Final%20-%20Vesu%20Collaborative%20Audit%20Report%201773874144.pdf) | [dexscreener](https://dexscreener.com/solana/7WwZwEr6UErTjsnnznqUtVJRi6BvGoj6vEsuMZkJi1oZ) |

## Shieldify (50)

| Date | Protocol | Launch | Match | Report | Token |
|---|---|---|---|---|---|
| 2025-05-21 | Added harmonix | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | [dexscreener](https://dexscreener.com/hyperevm/0x9e40194F97e3CBA554CF0095d5d8C415f1fBDF3f) |
| 2025-06-04 | Added Terplayer(Hodl) | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | — |
| 2025-06-10 | Added Möbius Exchange | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | — |
| 2025-06-10 | Added PenguinGotchi | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | — |
| 2025-06-11 | Added Multipli | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | [dexscreener](https://dexscreener.com/bsc/0xcF2C3aF91B5A55E283a8A8C2932B88009B557b4a) |
| 2025-06-18 | README.md | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | — |
| 2025-06-30 | Added Onchain Heroes | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | [cg-ambig](https://www.coingecko.com/en/coins/onchain) |
| 2025-07-04 | Added Credifi | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | — |
| 2025-07-08 | Added DaosLive | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | — |
| 2025-07-11 | Added Multipli Vault | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | [dexscreener](https://dexscreener.com/solana/Mr8yroJ1BPeWvupdh76yAsuJGJsSZSRUDXGypS4nsET) |
| 2025-07-16 | Added GlueX V2 | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | — |
| 2025-07-20 | Added Etherspot | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | — |
| 2025-08-05 | Added   for Onchain Heroes S2 (Phase2) | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | [cg-exact](https://www.coingecko.com/en/coins/force-protocol) |
| 2025-08-07 | Updated Daos live name to PudgyDAOs | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | [dexscreener](https://dexscreener.com/bsc/0x37924e3D522f936422587c7a03EB7773583258cd) |
| 2025-08-27 | Added   for Onchain Heroes - Genesis Bridge | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | [cg-exact](https://www.coingecko.com/en/coins/force-protocol) |
| 2025-08-30 | Added Beetle Game | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | [cg-exact](https://www.coingecko.com/en/coins/sisyphean-beetle) |
| 2025-09-04 | Added BeraRoot  repor | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | — |
| 2025-09-17 | Added two  reports for Terplayer | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | — |
| 2025-09-25 | Added SolusClub | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | — |
| 2025-10-03 | Added new  for Etherspot - Gas Tank Paymaster Module | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | [dexscreener](https://dexscreener.com/arbitrum/0x14af1804DBbf7D621ecC2901EEF292a24A0260eA) |
| 2025-10-08 | Added Honeypot Finance | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | [dexscreener](https://dexscreener.com/bsc/0x2eC42C18Fdd52Eb20Ae12E9C4C96FC7cb63aCbeC) |
| 2025-10-09 | Added Spellborne | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | — |
| 2025-10-17 | PudgyDAOs- | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | — |
| 2025-10-21 | Added Pudgy Strategy | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | [cg-ambig](https://www.coingecko.com/en/coins/pudgystrategy) |
| 2025-11-03 | Added Colb Finance | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | — |
| 2025-11-07 | Added Spellborne | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | — |
| 2025-12-11 | Added Harmonix Finance  reports for HAR Token Sale and Vesting contractss | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | [defillama](https://www.coingecko.com/en/coins/harmonix-finance) |
| 2025-12-17 | Added Prime Vaults | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | [cg-ambig](https://www.coingecko.com/en/coins/prime-2) |
| 2025-12-17 | Added Toki | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | [cg-ambig](https://www.coingecko.com/en/coins/toki-2) |
| 2025-12-18 | Added ColbFinance Web2 | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | [dexscreener](https://dexscreener.com/bsc/0x25e98856c6DD37FE1e7C8944B752bf54C5194444:4meme) |
| 2025-12-21 | Added Tollan Universe | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | [dexscreener](https://dexscreener.com/solana/3tUSDMPbdqgiNrCN2gxUqD94e6omZPP2bZfKsGDiSBHY) |
| 2026-01-15 | Added Shiny | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | [dexscreener](https://dexscreener.com/solana/CTDpCZejs8oi4dwGNqYZgHxr8GRj86PSMGsAz3cgKPYq) |
| 2026-01-22 | Added Shiny - Payment Router | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | [dexscreener](https://dexscreener.com/solana/CTDpCZejs8oi4dwGNqYZgHxr8GRj86PSMGsAz3cgKPYq) |
| 2026-01-28 | Added Rewardy Wallet | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | — |
| 2026-01-28 | Added Roots of Embervault - Ruyui | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | [defillama](https://www.coingecko.com/en/coins/mead-2) |
| 2026-02-03 | Added SoulsClub Wheel | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | [dexscreener](https://dexscreener.com/ethereum/0x40bc9509709e38c6d3b4a2f78f3cc0b8064cd8ade1a5fde0d29df017c27bbfd6) |
| 2026-02-04 | Added Onchain Heroes | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | [cg-ambig](https://www.coingecko.com/en/coins/onchain) |
| 2026-03-10 | Added HLOS - Hyperliquid | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | — |
| 2026-03-11 | Updated HLOS | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | — |
| 2026-03-13 | Added Abster | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | [cg-ambig](https://www.coingecko.com/en/coins/abster) |
| 2026-03-13 | Added Primev - Fast Settlement V3 | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | — |
| 2026-03-31 | Added Star Wolvez | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | [cg-ambig](https://www.coingecko.com/en/coins/star) |
| 2026-04-08 | Added Tulpea/SpringX  reports | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | — |
| 2026-04-09 | Added two reports | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | [dexscreener](https://dexscreener.com/bsc/0xB4Db9FCdA97fd7B02eAf1e8317E6DdB04BaCC1AF) |
| 2026-04-09 | Updated | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | — |
| 2026-04-14 | Added DEPTH Protocol | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | [defillama](https://www.coingecko.com/en/coins/depth-token) |
| 2026-04-27 | Added Topaz | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | — |
| 2026-04-27 | updated | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | — |
| 2026-04-28 | Added OnchainHeroes Valor | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | [dexscreener](https://dexscreener.com/solana/5mkCC42J6CxRf4i1wzggrnujbLedmtVsQtnkngwaLw4P) |
| 2026-04-29 | OnchainHeroes-Valor- | — | unmatched | [link](https://github.com/Shieldify-Security/audits-portfolio/tree/main/reports) | — |

## Spearbit (17)

| Date | Protocol | Launch | Match | Report | Token |
|---|---|---|---|---|---|
| 2025-06-01 | Superform v2 periphery | — | unmatched | [link](https://github.com/spearbit/portfolio/blob/master/pdfs/Superform-v2-periphery-Spearbit-Security-Review-June-2025.pdf) | [cg-exact](https://www.coingecko.com/en/coins/superform) |
| 2025-07-01 | Aragon | — | unmatched | [link](https://github.com/spearbit/portfolio/blob/master/pdfs/Aragon-Spearbit-Security-Review-July-2025.pdf) | [defillama](https://www.coingecko.com/en/coins/aragon) |
| 2025-07-01 | Neutrl | — | unmatched | [link](https://github.com/spearbit/portfolio/blob/master/pdfs/Neutrl-Spearbit-Security-Review-July-2025.pdf) | [dexscreener](https://dexscreener.com/ethereum/0x7E19F0253A564e026C63eeAA9338d6DBddeF3b09) |
| 2025-07-01 | Stackup | — | unmatched | [link](https://github.com/spearbit/portfolio/blob/master/pdfs/Stackup-Spearbit-Security-Review-July-2025.pdf) | — |
| 2025-08-01 | Etherex Contracts | — | unmatched | [link](https://github.com/spearbit/portfolio/blob/master/pdfs/Etherex-Contracts-Spearbit-Security-Review-August-2025.pdf) | [cg-exact](https://www.coingecko.com/en/coins/etherex) |
| 2025-08-01 | Morpho Vaults v2 fixes | — | unmatched | [link](https://github.com/spearbit/portfolio/blob/master/pdfs/Morpho-Vaults-v2-fixes-Spearbit-Security-Review-August-2025.pdf) | [cg-ambig](https://www.coingecko.com/en/coins/morpho) |
| 2025-09-01 | Beets Looped Sonic | — | unmatched | [link](https://github.com/spearbit/portfolio/blob/master/pdfs/Beets-Looped-Sonic-Spearbit-Security-Review-September-2025.pdf) | [cg-ambig](https://www.coingecko.com/en/coins/beets) |
| 2025-09-01 | Monad | — | unmatched | [link](https://github.com/spearbit/portfolio/blob/master/pdfs/Monad-Spearbit-Security-Review-September-2025.pdf) | [defillama](https://www.coingecko.com/en/coins/monad) |
| 2025-09-01 | Morpho | 2024-01-14 | alias | [link](https://github.com/spearbit/portfolio/blob/master/pdfs/Morpho-Spearbit-Security-Review-September-2025.pdf) | [cg-ambig](https://www.coingecko.com/en/coins/morpho) |
| 2025-09-01 | Optimism Verify Upgrade16 | — | unmatched | [link](https://github.com/spearbit/portfolio/blob/master/pdfs/Optimism-Verify-Upgrade16-Spearbit-Security-Review-September-2025.pdf) | [cg-exact](https://www.coingecko.com/en/coins/optimism) |
| 2025-09-01 | Steakhouse App Web2 | — | unmatched | [link](https://github.com/spearbit/portfolio/blob/master/pdfs/Steakhouse-App-Web2-Spearbit-Security-Review-September-2025.pdf) | [dexscreener](https://dexscreener.com/cronos/0x0A7A29A0dF6F2442e6270dc63DbA4dB8242fB616) |
| 2025-10-01 | Kyber Hook Uniswap Foundation | — | unmatched | [link](https://github.com/spearbit/portfolio/blob/master/pdfs/Kyber-Hook-Uniswap-Foundation-Spearbit-Security-Review-October-2025.pdf) | [dexscreener](https://dexscreener.com/solana/6botnAzs5mjPiEWGDbE42jHzqSaZeVKnbD98cmAaGByA) |
| 2025-11-01 | Aragon Generic Money | — | unmatched | [link](https://github.com/spearbit/portfolio/blob/master/pdfs/Aragon-Generic-Money-Spearbit-Security-Review-November-2025.pdf) | [defillama](https://www.coingecko.com/en/coins/aragon) |
| 2025-11-01 | Kinetiq | 2025-07-17 | prefix | [link](https://github.com/spearbit/portfolio/blob/master/pdfs/Kinetiq-Spearbit-Security-Review-November-2025.pdf) | [cg-exact](https://www.coingecko.com/en/coins/kinetiq) |
| 2025-12-01 | Strong DAO | — | unmatched | [link](https://github.com/spearbit/portfolio/blob/master/pdfs/Strong-DAO-Spearbit-Security-Review-December-2025.pdf) | [cg-ambig](https://www.coingecko.com/en/coins/strong) |
| 2026-01-01 | Buck Labs | — | unmatched | [link](https://github.com/spearbit/portfolio/blob/master/pdfs/Buck-Labs-Spearbit-Security-Review-January-2026.pdf) | [cg-ambig](https://www.coingecko.com/en/coins/buck-2) |
| 2026-01-01 | Tenbin | — | unmatched | [link](https://github.com/spearbit/portfolio/blob/master/pdfs/Tenbin-Spearbit-Security-Review-January-2026.pdf) | [dexscreener](https://dexscreener.com/ethereum/0x106f078085f8190a36428bc2246d50035512e6a04209000cebf30ddda14b2e7d) |

## Trail of Bits (46)

| Date | Protocol | Launch | Match | Report | Token |
|---|---|---|---|---|---|
| 2025-05-22 | reserve protocol security review and fix review | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [cg-ambig](https://www.coingecko.com/en/coins/reserve-3) |
| 2025-05-28 | Axiom Halo2 | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [cg-ambig](https://www.coingecko.com/en/coins/axiom) |
| 2025-05-28 | Lagrange LAToken | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [cg-exact](https://www.coingecko.com/en/coins/lagrange) |
| 2025-05-30 | Swap Coffee | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [cg-ambig](https://www.coingecko.com/en/coins/pacaswap) |
| 2025-06-02 | Whales DMCC Nominators and Holders | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [cg-exact](https://www.coingecko.com/en/coins/whales-market) |
| 2025-06-02 | mint/burn and block hash pusher | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [dexscreener](https://dexscreener.com/solana/G8z4q2RV7fELivshLkFXiQbRBFEP6bAAS3tJHZUyjmGe) |
| 2025-06-03 | FIVA yield tokenization and Evaa integration | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [dexscreener](https://dexscreener.com/bsc/0x26deB24a2623Cf54452Ab5183E2C34551831D54d) |
| 2025-06-05 | Otim | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | — |
| 2025-06-06 | Fabric Labs Zipper Protocol | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [defillama](https://www.coingecko.com/en/coins/fabric) |
| 2025-06-09 | Silence Labs Silent Shard | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [dexscreener](https://dexscreener.com/solana/3wxhFgvVYGStoQj3XvMArNQF66WamWcVy4EgwBJfK1bM) |
| 2025-06-13 | Bacon Labs Bunni v2 | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [cg-exact](https://www.coingecko.com/en/coins/bank-of-america-ondo-tokenized-stocks) |
| 2025-06-13 | Offchain SetCoreGovernorQuorumAction | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [cg-ambig](https://www.coingecko.com/en/coins/offchain) |
| 2025-06-18 | Reserve Protocol Solidity 4.0.0 | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [cg-ambig](https://www.coingecko.com/en/coins/reserve-3) |
| 2025-07-09 | Polygon Labs Iden3 Circuits | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [dexscreener](https://dexscreener.com/solana/768zza7WTmR4Bq9zvFXKpPgKQbTzJgZn8UmghWZNx9kR) |
| 2025-07-10 | Scroll Feynman upgrade | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [cg-exact](https://www.coingecko.com/en/coins/scroll) |
| 2025-07-10 | updated Swap Coffee TON DEX | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [cg-ambig](https://www.coingecko.com/en/coins/pacaswap) |
| 2025-07-11 | updated Swap Coffee | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [cg-ambig](https://www.coingecko.com/en/coins/pacaswap) |
| 2025-07-21 | CAP Labs | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [cg-ambig](https://www.coingecko.com/en/coins/cap-2) |
| 2025-07-23 | Swap Coffee TON DEX | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [cg-ambig](https://www.coingecko.com/en/coins/pacaswap) |
| 2025-08-07 | 4 2023 Solana | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [dexscreener](https://dexscreener.com/solana/GhhUiNcoFKEtZ9RTGd1DgHHouDAJrW9DDADmX13jdGEY) |
| 2025-08-26 | gemini smart wallet | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [cg-ambig](https://www.coingecko.com/en/coins/gemini-2) |
| 2025-08-27 | Meta Whatsapp private processing | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [cg-ambig](https://www.coingecko.com/en/coins/meta-2) |
| 2025-08-28 | EVAA Finance | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [cg-exact](https://www.coingecko.com/en/coins/evaa-protocol) |
| 2025-09-02 | Discord E2EE WebAssembly | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [dexscreener](https://dexscreener.com/bsc/0xE7E2EEe1e3Cda395f87Ef609C6D3bb1430FE8767) |
| 2025-09-05 | report and update README with | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [dexscreener](https://dexscreener.com/solana/Hbi14thnGfHncVpbdbKMzPgGg2UX5o8WWP2NYrSiaLTR) |
| 2025-09-11 | Google Longfellow | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [dexscreener](https://dexscreener.com/solana/5aKNfxWikh2h1VVCKh22PNGaoUpeKc6rK8AvBRnuTAGy) |
| 2025-09-12 | Shape token | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [cg-ambig](https://www.coingecko.com/en/coins/shape) |
| 2025-10-03 | Radius Technology EVMAuth | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | — |
| 2025-10-24 | VeChain VeChainThor Hayabusa Upgrade | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [cg-exact](https://www.coingecko.com/en/coins/vechain) |
| 2025-11-26 | Oisy | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | — |
| 2025-12-01 | 3 Offchain | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [cg-ambig](https://www.coingecko.com/en/coins/offchain) |
| 2025-12-01 | AvalancheGo | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | — |
| 2025-12-08 | Offchain quorum changes | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [cg-ambig](https://www.coingecko.com/en/coins/offchain) |
| 2025-12-16 | Zoo KittyCAD | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [cg-ambig](https://www.coingecko.com/en/coins/zoo) |
| 2026-02-02 | new | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [dexscreener](https://dexscreener.com/arbitrum/0x14af1804DBbf7D621ecC2901EEF292a24A0260eA) |
| 2026-02-10 | Aave v4 | 2026-03-30 | exact | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [cg-ambig](https://www.coingecko.com/en/coins/aave) |
| 2026-02-27 | two Anza | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | — |
| 2026-03-06 | Anza BLS Signatures | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [dexscreener](https://dexscreener.com/pulsechain/0xAFAB18095911cDa620834BD6F7Fa1e917A18ADc7) |
| 2026-03-12 | Franklin Templeton Aptos | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [cg-exact](https://www.coingecko.com/en/coins/franklin) |
| 2026-03-13 | Liquidium cross chain | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [defillama](https://www.coingecko.com/en/coins/liquidium-token) |
| 2026-04-07 | Shape TokenLock | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [cg-ambig](https://www.coingecko.com/en/coins/shape) |
| 2026-04-24 | Gensyn Delphi DPM | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [cg-exact](https://www.coingecko.com/en/coins/gensyn) |
| 2026-04-24 | libVLC | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | — |
| 2026-04-30 | Franklin Templeton BenjiSwap | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [cg-exact](https://www.coingecko.com/en/coins/franklin) |
| 2026-05-11 | Kiln Lagoon | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | — |
| 2026-05-13 | Obsidian Sync | — | unmatched | [link](https://github.com/trailofbits/publications/tree/master/reviews) | [cg-exact](https://www.coingecko.com/en/coins/obsidian-2) |

## TrustSec (11)

| Date | Protocol | Launch | Match | Report | Token |
|---|---|---|---|---|---|
| 2025-12-01 | HoneyJar: SF Contracts | — | unmatched | [link](https://trustsec.xyz/audits) | — |
| 2026-01-01 | Goon | — | unmatched | [link](https://trustsec.xyz/audits) | [cg-ambig](https://www.coingecko.com/en/coins/goon) |
| 2026-01-01 | Hydrogen Labs: RubiconSEI | — | unmatched | [link](https://trustsec.xyz/audits) | [dexscreener](https://dexscreener.com/solana/3wxhFgvVYGStoQj3XvMArNQF66WamWcVy4EgwBJfK1bM) |
| 2026-01-01 | Reserve Protocol 4.2.0 | — | unmatched | [link](https://trustsec.xyz/audits) | [cg-ambig](https://www.coingecko.com/en/coins/reserve-3) |
| 2026-01-01 | Rysk: Premium | — | unmatched | [link](https://trustsec.xyz/audits) | [dexscreener](https://dexscreener.com/cronos/0x17aE6fD27C01382E6222419D0Af1FcDb2063e54D) |
| 2026-02-01 | Rysk: V12 Gas Changes | — | unmatched | [link](https://trustsec.xyz/audits) | [dexscreener](https://dexscreener.com/cronos/0x17aE6fD27C01382E6222419D0Af1FcDb2063e54D) |
| 2026-04-01 | OlympusDAO: Incentive Distribution | — | unmatched | [link](https://trustsec.xyz/audits) | [defillama](https://www.coingecko.com/en/coins/olympus) |
| 2026-04-01 | The Graph PR #1301 | — | unmatched | [link](https://trustsec.xyz/audits) | [cg-ambig](https://www.coingecko.com/en/coins/thena) |
| 2026-04-01 | Venice.ai: Staking Upgrade | — | unmatched | [link](https://trustsec.xyz/audits) | — |
| 2026-05-01 | Morpho | 2024-01-14 | alias | [link](https://trustsec.xyz/audits) | [cg-ambig](https://www.coingecko.com/en/coins/morpho) |
| 2026-05-01 | Rysk: Lean Gamma | — | unmatched | [link](https://trustsec.xyz/audits) | [dexscreener](https://dexscreener.com/cronos/0x17aE6fD27C01382E6222419D0Af1FcDb2063e54D) |
