# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Common Changelog](https://common-changelog.org).

[1.3.3]: https://github.com/valory-xyz/autonolas-registries/compare/v1.2.7...v1.3.3
[1.2.7]: https://github.com/valory-xyz/autonolas-registries/compare/v1.2.6...v1.2.7
[1.2.6]: https://github.com/valory-xyz/autonolas-registries/compare/v1.2.4...v1.2.6
[1.2.4]: https://github.com/valory-xyz/autonolas-registries/compare/v1.2.3...v1.2.4
[1.2.3]: https://github.com/valory-xyz/autonolas-registries/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/valory-xyz/autonolas-registries/compare/v1.1.10...v1.2.2
[1.1.10]: https://github.com/valory-xyz/autonolas-registries/compare/v1.1.9...v1.1.10
[1.1.9]: https://github.com/valory-xyz/autonolas-registries/compare/v1.1.8...v1.1.9
[1.1.8]: https://github.com/valory-xyz/autonolas-registries/compare/v1.1.7...v1.1.8
[1.1.7]: https://github.com/valory-xyz/autonolas-registries/compare/v1.1.6...v1.1.7
[1.1.6]: https://github.com/valory-xyz/autonolas-registries/compare/v1.1.4...v1.1.6
[1.1.5]: https://github.com/valory-xyz/autonolas-registries/compare/v1.1.4...v1.1.5
[1.1.4]: https://github.com/valory-xyz/autonolas-registries/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/valory-xyz/autonolas-registries/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/valory-xyz/autonolas-registries/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/valory-xyz/autonolas-registries/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/valory-xyz/autonolas-registries/compare/v1.0.3...v1.1.0
[1.0.3]: https://github.com/valory-xyz/autonolas-registries/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/valory-xyz/autonolas-registries/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/valory-xyz/autonolas-registries/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/valory-xyz/autonolas-registries/releases/tag/v1.0.0


## [v1.3.3] - 2026-05-07

### Changed

- Created `IdentityRegistry` and `IdentityRegistryBridger` contracts implementing the ERC-8004 extension, with `ServiceManager` updated to support 8004 linking ([#232](https://github.com/valory-xyz/autonolas-registries/pull/232), [#234](https://github.com/valory-xyz/autonolas-registries/pull/234), [#235](https://github.com/valory-xyz/autonolas-registries/pull/235), [#239](https://github.com/valory-xyz/autonolas-registries/pull/239), [#241](https://github.com/valory-xyz/autonolas-registries/pull/241))
- Created `ApplicationClassifier` and `ApplicationClassifierProxy` contracts ([#231](https://github.com/valory-xyz/autonolas-registries/pull/231), [#244](https://github.com/valory-xyz/autonolas-registries/pull/244))
- Refactored reward distribution flow on `StakingBase` ([#227](https://github.com/valory-xyz/autonolas-registries/pull/227), [#229](https://github.com/valory-xyz/autonolas-registries/pull/229))
- Added recovery script and tests covering loss of service Agent EOA access via the `RecoveryModule` contract ([#283](https://github.com/valory-xyz/autonolas-registries/pull/283))
- Deployed `ServiceManager` (post-8004) across production chains ([#243](https://github.com/valory-xyz/autonolas-registries/pull/243), [#246](https://github.com/valory-xyz/autonolas-registries/pull/246), [#270](https://github.com/valory-xyz/autonolas-registries/pull/270))
- Deployed `IdentityRegistry` and `IdentityRegistryBridger` on Arbitrum, Base, Gnosis and Optimism ([#271](https://github.com/valory-xyz/autonolas-registries/pull/271))
- Deployed `ComplementaryServiceMetadata` on Arbitrum and Celo ([#281](https://github.com/valory-xyz/autonolas-registries/pull/281))
- Deployed staking and recovery contracts on Celo ([#272](https://github.com/valory-xyz/autonolas-registries/pull/272), [#273](https://github.com/valory-xyz/autonolas-registries/pull/273))
- Deployed `HashCheckpoint` ([#256](https://github.com/valory-xyz/autonolas-registries/pull/256))
- Deployed `HashCheckpoint` on Ethereum mainnet at `0x50a52d398890Edb1932521725014AC7A2664eA25` (verified; owner set to the Timelock, matching the L2 deployments)
- Participated in the Code4rena (C4A) Olas 2026-01 external audit and addressed findings, including post-C4R hardening of `StakingBase`, `StakingNativeToken` and `StakingToken` and an extended reentrancy lock on derivative entry points ([#286](https://github.com/valory-xyz/autonolas-registries/pull/286), [#287](https://github.com/valory-xyz/autonolas-registries/pull/287), [#288](https://github.com/valory-xyz/autonolas-registries/pull/288), [#289](https://github.com/valory-xyz/autonolas-registries/pull/289))
- Hardened `ServiceManager` to enforce a 1:1 multisig↔service binding (added `bindMultisig` and the `MultisigAlreadyBound` guard in `deploy`), remediating an Immunefi-reported same-address `RecoveryModule` takeover (report 81064); deployed the fixed implementation across production chains and back-filled the binding for the existing service fleet ([#307](https://github.com/valory-xyz/autonolas-registries/pull/307))
- Performed internal audits 13–17 covering the 8004 extension, reward distribution, recovery flow and post-C4A re-audit ([audit13](https://github.com/valory-xyz/autonolas-registries/tree/main/audits/internal13), [audit14](https://github.com/valory-xyz/autonolas-registries/tree/main/audits/internal14), [audit15](https://github.com/valory-xyz/autonolas-registries/tree/main/audits/internal15), [audit16](https://github.com/valory-xyz/autonolas-registries/tree/main/audits/internal16), [audit17](https://github.com/valory-xyz/autonolas-registries/tree/main/audits/internal17))
- Migrated `docs/Vulnerabilities_list_registries.md` to markdown with relative links and updated the static-audit pipeline ([#274](https://github.com/valory-xyz/autonolas-registries/pull/274), [#277](https://github.com/valory-xyz/autonolas-registries/pull/277), [#285](https://github.com/valory-xyz/autonolas-registries/pull/285))
- Updated documentation

## [v1.2.7] - 2025-08-08
- Development of `ComplementaryServiceMetadata` contract
- Deployment of `ComplementaryServiceMetadata` contract on Gnosis and Base, `RecoveryModule` and `SafeMultisigWithRecoveryModule` contracts on Arbitrum, Ethereum, Gnosis, Base, Optimism, Mode, Polygon, Celo ([#216](https://github.com/valory-xyz/autonolas-registries/pull/216))
- Adjusting static audit

## [v1.2.6] - 2025-05-02
- Development of `RecoveryModule` and `SafeMultisigWithRecoveryModule` contracts ([#205](https://github.com/valory-xyz/autonolas-registries/pull/205))

## [v1.2.4] - 2024-11-19
- Deployment of canonical GnosisSafeMultisig on Optimism and Base ([#202](https://github.com/valory-xyz/autonolas-registries/pull/202))

## [v1.2.3] - 2024-11-01
- Deploying full light protocol with staking contracts to Mode ([#198](https://github.com/valory-xyz/autonolas-registries/pull/198))
- Adjusting static audit

## [1.2.2] - 2024-07-29

### Changed

- Introducing Service Staking according to [PoAA Whitepaper](https://staking.olas.network/poaa-whitepaper.pdf)
- Refactored `StakingBase` for revised service staking ([#166](https://github.com/valory-xyz/autonolas-registries/pull/166)), with the subsequent internal audit ([#167](https://github.com/valory-xyz/autonolas-registries/pull/167))
- Created `StakingFactory`, `StakingProxy`, `StakingActivityChecker` and  `StakingVerifier`
- Participated in a complete [C4R audit competition](https://github.com/code-423n4/2024-05-olas-findings) and addressed findings
- Deployed `StakingToken`, `StakingFactory`, and  `StakingVerifier` ([#191](https://github.com/valory-xyz/autonolas-registries/pull/191))

## [1.1.10] - 2024-03-01

_No bytecode changes_.

### Changed

- Deployed `SeviceRegistryL2`, `ServiceRegistryTokenUtility`, `ServiceManagerToken`, `OperatorWhitelist`, `GnosisSafeMultisig`, `GnosisSafeSameAddressMultisig` contracts on Optimism, Base, Celo ([#155](https://github.com/valory-xyz/autonolas-registries/pull/155))

## [1.1.9] - 2024-01-29

_No bytecode changes_.

### Changed

- Deployed `SeviceRegistryL2`, `ServiceRegistryTokenUtility`, `ServiceManagerToken`, `OperatorWhitelist`, `GnosisSafeMultisig`, `GnosisSafeSameAddressMultisig` contracts on Arbitrum ([#148](https://github.com/valory-xyz/autonolas-registries/pull/148))
- Deployed `ServiceRegistryTokenUtility`, `ServiceManagerToken` and `OperatorWhitelist` contracts on Polyon ([#145](https://github.com/valory-xyz/autonolas-registries/pull/148))

## [1.1.8] - 2024-01-23

### Changed

- Refactored `ServiceStakingBase` for service staking ([#141](https://github.com/valory-xyz/autonolas-registries/pull/141)) with the subsequent internal audit ([#143](https://github.com/valory-xyz/autonolas-registries/pull/143)) 
- Refactored `ServiceStakingBase` for internal audit reaction ([#146](https://github.com/valory-xyz/autonolas-registries/pull/146)) 
- Updated documentation

## [1.1.7] - 2023-11-24
- Created `ServiceStakingBase` , `ServiceStakingNativeToken`, `ServiceStakingToken` for service staking. The latest internal audits with a focus on the above contracts is located in ([audit4](https://github.com/valory-xyz/autonolas-registries/tree/main/audits/internal4)) 
- Refactored and redeployed `GnosisSafeSameAddressMultisig` contract for checking multisig proxy bytecode hashes ([#126](https://github.com/valory-xyz/autonolas-registries/pull/126))
- Updated documentation
- Added tests

## [1.1.6] - 2023-09-22

_No bytecode changes_.

### Changed

- Deployed `ServiceRegistryTokenUtility`, `ServiceManagerToken` and `OperatorWhitelist` contracts on gnosis ([#117](https://github.com/valory-xyz/autonolas-registries/pull/117))
- Added the chaind audit script to check throughout all the deployed contracts and configuration on corresponding chains ([#109](https://github.com/valory-xyz/autonolas-registries/pull/109))
- Updated documentation
- Added tests

## [1.1.5] - 2023-10-04

_No bytecode changes_.

### Changed

- Latest external audit of registries contracts.

## [1.1.4] - 2023-08-08

_No bytecode changes_.

### Changed

- Updating Solana scripts
- Updating default deployment script for the CLI utilization

## [1.1.3] - 2023-06-30

### Changed

- Created and deployed `ServiceRegistrySolana` program - the implementation of a service registry concept on Solana network ([#101](https://github.com/valory-xyz/autonolas-registries/pull/101))
  with the subsequent internal audit ([audit3](https://github.com/valory-xyz/autonolas-registries/tree/main/audits/internal3))
- Updated documentation
- Added tests

## [1.1.2] - 2023-05-10

_No bytecode changes_.

### Changed

- L2 protocol deployment with `ServiceRegistryL2` contract on Polygon and Gnosis chains ([#95](https://github.com/valory-xyz/autonolas-registries/pull/95))
- Added tests

## [1.1.1] - 2023-05-09

### Changed

- Updated `ServiceManagerToken` contract based on the `OperatorSignedHashes` one such that operators are able to register agent instances and unbond via signatures ([#83](https://github.com/valory-xyz/autonolas-registries/pull/83))
  with the subsequent internal audit ([audit3](https://github.com/valory-xyz/autonolas-registries/tree/main/audits/internal3))
- Deployed `ServiceRegistryTokenUtility`, `ServiceManagerToken` and `OperatorWhitelist` contracts
- Updated documentation
- Added tests

## [1.1.0] - 2023-04-28

### Changed

- Created `ServiceRegistryTokenUtility`, `ServiceManagerToken` and `OperatorWhitelist` contracts ([#73](https://github.com/valory-xyz/autonolas-registries/pull/73))
  that allow register services with an ERC20 token security and whitelist operators that are authorized to register agent instances.
- Performed the internal audit([audit2](https://github.com/valory-xyz/autonolas-registries/tree/main/audits/internal2))
- Updated documentation
- Added tests
- Added known vulnerabilities

## [1.0.3] - 2023-04-21

### Changed

- Updated `ServiceRegistryL2` contract that represents the service functionalities on L2 ([#67](https://github.com/valory-xyz/autonolas-registries/pull/67))
- Updated documentation
- Added tests
- Added known vulnerabilities

## [1.0.2] - 2023-01-24

_No bytecode changes_.

### Changed

- Updated documentation
- Account for deployment of contracts via CLI

## [1.0.1] - 2022-12-09

### Changed

- Updated and deployed `GnosisSafeMultisig` contract ([#37](https://github.com/valory-xyz/autonolas-registries/pull/37))
- Created and deployed `GnosisSafeSameAddressMultisig` contract ([#40](https://github.com/valory-xyz/autonolas-registries/pull/40))
- Created `ServiceRegistryL2` contract that represents the service functionalities on L2 ([#41](https://github.com/valory-xyz/autonolas-registries/pull/41))
- Updated documentation
- Added more tests
- Addressed known vulnerabilities

## [1.0.0] - 2022-07-20

### Added

- Initial release