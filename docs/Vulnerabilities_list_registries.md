# Contracts vulnerabilities

## Vulnerabilities list

- [Involved contracts and level of the bugs](#involved-contracts-and-level-of-the-bugs)
- [Vulnerabilities](#vulnerabilities)
    - [1. tokenURI function](#1-tokenuri-function)
    - [2. create function](#2-create-function)
    - [3. update function (zero bonds)](#3-update-function-zero-bonds)
    - [4. update function (replacing agent Ids)](#4-update-function-replacing-agent-ids)
    - [5. drain function](#5-drain-function)
    - [6. _checkTokenStakingDeposit function](#6-_checktokenstakingdeposit-function)
    - [7. _isRatio function](#7-_isratio-function)
    - [8. stake function](#8-stake-function)
    - [9. unstake function](#9-unstake-function)
    - [10. checkpoint function: O(n) complexity due to gas overflow](#10-checkpoint-function-on-complexity-and-dos-due-to-gas-overflow)
    - [11. deploy function](#11-deploy-function)
    - [12. create function](#12-create-function)
    - [13. execTransaction return value in RecoveryModule and other multisig creating contracts](#13-exectransaction-return-value-in-recoverymodule-and-other-multisig-creating-contracts)
    - [14. registerAgentsWithSignature operator whitelist bypass](#14-registeragentswithsignature-operator-whitelist-bypass)
    - [15. registerAgentsWithSignature missing msg.value validation](#15-registeragentswithsignature-missing-msgvalue-validation)
    - [16. slash mechanism abuse by service owner](#16-slash-mechanism-abuse-by-service-owner)
    - [17. registerAgentsWithSignature missing deadline and maximum bond parameters](#17-registeragentswithsignature-missing-deadline-and-maximum-bond-parameters)
    - [18. registerAgents agent instance registration DoS](#18-registeragents-agent-instance-registration-dos)
    - [19. slash and proportional RewardDistributionType split](#19-slash-and-proportional-rewarddistributiontype-split)
    - [20. checkpoint function during absence of rewards](#20-checkpoint-function-during-absence-of-rewards)
    - [21. calculateStakingLastReward rounding dust](#21-calculatestakinglastreward-rounding-dust)
    - [22. ServiceRegistry registerAgents / update / activateRegistration missing reentrancy guard](#22-serviceregistry-registeragents--update--activateregistration-missing-reentrancy-guard)
    - [23. deploy same-address multisig takeover (RecoveryModule)](#23-deploy-same-address-multisig-takeover-recoverymodule)
    - [24. Safe proxy-hash validation checks proxy shape, not singleton identity](#24-safe-proxy-hash-validation-checks-proxy-shape-not-singleton-identity)
    - [25. ERC-8004 legacy migration overwrites a shared Safe's existing service identity](#25-erc-8004-legacy-migration-overwrites-a-shared-safes-existing-service-identity)
    - [26. Former service agent can mutate the ERC-8004 identity after final unbond](#26-former-service-agent-can-mutate-the-erc-8004-identity-after-final-unbond)
    - [27. Direct unbond leaves a pre-signed unbond authorization replayable](#27-direct-unbond-leaves-a-pre-signed-unbond-authorization-replayable)
    - [28. Direct registration leaves a pre-signed registration authorization replayable](#28-direct-registration-leaves-a-pre-signed-registration-authorization-replayable)
    - [29. Agent instance addresses are neither validated nor proven controlled](#29-agent-instance-addresses-are-neither-validated-nor-proven-controlled)
    - [30. PolySafe creation can be front-run, stranding the intended service identity](#30-polysafe-creation-can-be-front-run-stranding-the-intended-service-identity)
    - [31. `RecoveryModule.recoverAccess` fails when the service owner is already the last Safe owner](#31-recoverymodulerecoveraccess-fails-when-the-service-owner-is-already-the-last-safe-owner)
    - [32. Staking instance verification is performed once and never revisited](#32-staking-instance-verification-is-performed-once-and-never-revisited)
    - [33. Staking snapshots are suppressed while the reward reserve is empty](#33-staking-snapshots-are-suppressed-while-the-reward-reserve-is-empty)
    - [34. `RecoveryModule.create` accepts a Safe that has no recovery module enabled](#34-recoverymodulecreate-accepts-a-safe-that-has-no-recovery-module-enabled)
    - [35. Service multisig creation accepts a caller-supplied fallback handler](#35-service-multisig-creation-accepts-a-caller-supplied-fallback-handler)
    - [36. Agent Ids on the L2 service registry are signalling values, not credentials](#36-agent-ids-on-the-l2-service-registry-are-signalling-values-not-credentials)
    - [37. Failed activity-counter read replaces a service's saved baseline](#37-failed-activity-counter-read-replaces-a-services-saved-baseline)
    - [38. Signed registration does not bind service composition](#38-signed-registration-does-not-bind-service-composition)

## Involved contracts and level of the bugs

The present document aims to point out some vulnerabilities in the [autonolas-registry](https://github.com/valory-xyz/autonolas-registries)
contracts.

## Vulnerabilities

### 1. `tokenURI` function

**Severity**: Low

The following function is implemented in the GenericRegistry contract:

```solidity
function tokenURI(uint256 unitId) public view virtual override returns (string memory)
```

This function is defined by the [EIP-721 standard](https://eips.ethereum.org/EIPS/eip-721). The standard states that the function is
supposed to throw if `unitId` is not a valid NFT. However, in our contract, the function does
not revert if the `unitId` is out of bounds, but just returns the value of a string with the
defined prefix and 64 zeros derived from a zero bytes32 value.

Therefore, we recommend checking the return value of this view function, and if the last
64 symbols are zero, consider it to be an invalid NFT. Also one might use the `exists()`
function to preliminary check if the requested NFT Id exists.

### 2. `create` function

**Severity**: Low

The following function is implemented in the GnosisSafeMultisig contract:

```solidity
function create(address[] memory owners, uint256 threshold, bytes memory data) external returns (address multisig)
```

This function creates a Safe service multisig when the service is deployed. Since
Autonolas protocol follows an optimistic design, none of the fields for the Safe multisig
creation are restricted. This way, the service owner might pass the *payload* field as they
feel fit for the purposes of the service multisig. That said, any possible malicious behavior
can also be embedded in the *payload* value.

In the event of the intended malicious multisig creation, the Autonolas protocol is not
affected, however, accounts interacting with the corresponding service might bear
eventual consequences of such a setup.

We strongly recommend not abusing the *payload* field of the service multisig when
deploying the service to perform any malicious actions.

### 3. `update` function (zero bonds)

**Severity**: Low

The following function is implemented in the ServiceRegistry and ServiceRegistryL2
contracts:

```solidity
function update(address serviceOwner, bytes32 configHash, uint32[] memory agentIds, uint32 threshold, uint256 serviceId) external returns (bool success)
```

This function allows updating a service in a *pre-registration* state in a CRUD way. E.g. if
there is a need to remove `agentIds[i]` from the canonical agents making up the
service, then it is sufficient to call this function and update it in such a way that a
corresponding slots field is set to zero, i.e., `agentParam[i].slots=0`, also adjusting
the `threshold`.

When an agent slot is non-zero, and an operator can register an agent instance for that
slot, it is necessary that the corresponding agent bond is non-zero. In the current
implementation, there is no check for agent bonds to be different from zero if the
corresponding agent slot is non-zero. This vulnerability would enable an operator to
register an agent instance without the corresponding security bond. Hence, the operator
would not be affected by any possible slashing condition if the total operator bond is
equal to zero.

This vulnerability is addressed for the ServiceRegistry contract and ServiceRegistryL2 by
adding the zero-value check on the service manager level. Specifically, [serviceManager](../contracts/ServiceManager.sol)
contract handles the [check](../contracts/ServiceManager.sol#L298-L302) before calling the original serviceRegistry's update() method
(and the equivalent check on the token path immediately below it).
See [the test](../test/ServiceManagerToken.js#L326-L333)
proving that the issue is resolved.

In absence of redeploying a new manager for the ServiceRegistryL2 contract on other
chains, we recommend that service owners assign a zero-value to agent bonds only if the
corresponding agent slot is zero.

### 4. `update` function (replacing agent Ids)

**Severity**: Low

The following function is implemented in the ServiceRegistry and ServiceRegistryL2
contract:

```solidity
function update(address serviceOwner, bytes32 configHash, uint32[] memory agentIds, uint32 threshold, uint256 serviceId) external returns (bool success)
```

As described earlier, this function allows updating a service in a *pre-registration* state in a
CRUD way. To save on transaction gas costs, the function is implemented via an optimistic
approach.

Specifically, the service owner might not specify that some of the *agent Ids* of the
previous setup must be taken out of the system (by setting corresponding *slots* variable
to zero). This means that operators are able to register agent instances specifying
non-declared service agent Ids (as those were deliberately left in the corresponding map
from the previous setup). This might lead to deploying the service on *agent Ids* from the
previous setup, declaring that they actually run on current ones (as retrieved via the
*getService()* view function).

We strongly recommend not abusing the *update()* function in order to deploy the service
to perform any malicious actions by using undeclared *agent Ids*, since this behavior is
easily spotted off-chain.

**The stale mapping can also freeze a service, which this entry previously did not record.**
Earlier revisions stated there was "no possible direct damage to the protocol". That
understates it. Because the omitted ids keep their `(serviceId, agentId)` parameters, a later
`registerAgents()` can consume the service's remaining slot capacity against those stale ids,
while `_getAgentInstances()` enumerates only the *current* canonical ids. Deployment then builds
an owner array containing a zero address, Safe setup reverts, and the service cannot be deployed.
Terminating it leaves it in `TerminatedBonded` until the operator unbonds, so the service's
lifecycle is stuck until that happens.

The damage is confined to the service whose owner performed the `update()` — no other service,
and no protocol-level accounting, is affected — and the escape hatch (operator unbond) always
exists. But it is a real stuck state reachable through ordinary use of the function, not merely
a bookkeeping discrepancy, and a service owner should treat leaving stale agent ids in place as
capable of bricking their own service rather than as a cosmetic inconsistency.

There is a second route to a stuck service through the same stale mapping, which does not require
a zero address to reach Safe setup. Registrations against an omitted id increment
`service.numAgentInstances`, but `maxNumAgentInstances` is recomputed over the *kept* ids only and
therefore excludes those slots. The count can consequently **exceed** the maximum — contradicting
the invariant stated on the field itself, that it "is less or equal to maxNumAgentInstances" — and
because the transition to `FinishedRegistration` is a strict equality:

```solidity
if (service.numAgentInstances == service.maxNumAgentInstances) {
    service.state = ServiceState.FinishedRegistration;
}
```

once the count has overshot, that equality can never hold again for the round and the service cannot
reach deployment at all.

**Mitigation.** When calling `update()`, explicitly zero the `slots` for every agent id being
removed, so no stale `(serviceId, agentId)` parameters remain to be registered against. On a
future `ServiceRegistry` revision, clear the parameters of omitted ids inside `update()` rather
than leaving them for the caller to tidy — note this is reachable from `ServiceManager`, which
wraps `update()`, so it does not require changing the registry itself.

### 5. `drain` function

**Severity**: Informative

The following function is implemented in the ServiceRegistryTokenUtility contract:

```solidity
function drain(address token) external returns (uint256 amount)
```

The primary purpose of this function is to allow the removal of slashed tokens, other than
chain-native tokens, from the contract.

By design, in the current setup of the Treasury contract, there is currently no mechanism
in place to facilitate the removal of tokens other than ETH that have not been added to the
Treasury through the treasury `depositTokenForOLAS()` method. Therefore, we strongly
advise against assigning the drainer role to the Treasury contract for
ServiceRegistryTokenUtility contract deployed on Ethereum.

### 6. `_checkTokenStakingDeposit` function

**Severity**: Informative

The following function is implemented in the ServiceRegistryTokenUtility contract:

```solidity
function _checkTokenStakingDeposit(uint256 serviceId, uint256 stakingDeposit, uint32[] memory) internal view virtual
```

The primary purpose of this function is to ensure that the service owner's security
deposit and the operator bonds are correctly configured. Specifically, it checks that the
service owner's security deposit (*securityDeposit*) and the *bond* for each operator are
greater than or equal to *minStakingDeposit*. Given that *securityDeposit* is defined as the
maximum among the operator bonds (max(*bond*)), when *minStakingDeposit* equals
*securityDeposit*, the following relationship holds:

*minStakingDeposit = securityDeposit >= bond >= minStakingDeposit*

This ensures that *securityDeposit = minStakingDeposit = bond* for each operator bond.
It's important to note that the service registry and service registry utility tokens do not
enforce this requirement at the service level.

If one attempts to stake a service with a *securityDeposit* equal to *minStakingDeposit* and
operator bonds that differ (e.g., *bond[i] > bond[j]*), it is recommended to terminate and
update the service configuration to ensure compatibility with the staking logic.

### 7. `_isRatio` function

**Severity**: Informative

The following function is implemented in the StakingActivityChecker contract:

```solidity
function isRatioPass(uint256[] memory curNonces, uint256[] memory lastNonces, uint256 ts)
```

This function checks if the service multisig liveness ratio meets the defined threshold.
The provided implementation serves as an illustrative example, and we highlight that
multisig nonces are not tamper-resistant (cf. [InternalAudit4](../audits/internal4/README.md) for more details on this). It is
therefore recommended to extend the basic `isRatioPass()` functionality in the
StakingActivityChecker to verify whether specific on-chain actions occur within
designated time frames. For a tamper-resistant check on on-chain activity, you can
consider the one implemented in MechActivityChecker.sol in this [repository](https://github.com/valory-xyz/ai-registry-mech).

Additionally, the protocol optimistically assumes that the StakingActivityChecker contract
used for deploying staking instances is implemented with a correct logic. Therefore,
unless unexpected behavior such as reverts or non-boolean returns occur, the contract's
results will be considered accurate. However, this optimistic assumption can be exploited
by malicious users. For instance, malicious users could deploy multiple contracts with
flawed activity checks that always return true. They could then vote for these contracts,
causing the OLAS amount to be distributed to all stakers, including those without activity.
Conversely, malicious users could deploy contracts with incorrect liveness checks that
always return false, leading to a situation where the OLAS amount is sent, but funds
remain stuck in the staking contracts and cannot be recovered.

The following measures can be considered to mitigate eventual abuses:
1. Set a Sensible Threshold: The DAO needs to establish a sensible threshold to
   enable staking emissions.
2. On-Chain Blacklist: Implement an on-chain blacklist that can be updated through
   governance votes, allowing the community to monitor and exclude malicious
   contracts.
3. Off-Chain Reputation System: Consider using an off-chain reputation system,
   possibly leveraging oracles, to assess the trustworthiness of contracts.

### 8. `stake` function

**Severity**: Informative

The following function is implemented in the StakingFactory contract:

```solidity
function stake(uint256 serviceId) external
```

The function stakes a specified service. However, if the service was evicted, it cannot be
staked again until it is explicitly unstaked.

### 9. `unstake` function

**Severity**: Informative

The following function is implemented in the StakingBase contract:

```solidity
function unstake(uint256 serviceId) external returns (uint256 reward)
```

The function unstakes a previously staked service. If there are no available rewards left
on a staking contract, the service can be unstaked immediately at any time. However, if
there are even small funds deposited on the staking contract, the service will not be
unstaked. It is not considered to be a griefing attack, since the unstake time is
pre-defined via a `minStakingDuration` parameter. After that time, the service is
unstaked without any concern of zero or non-zero available rewards. When the service is
staked, it implicitly agrees to be staked for at least the `minStakingDuration`.

### 10. `checkpoint` function: O(n) complexity and DoS due to gas overflow

**Severity**: High

The following function is implemented in the StakingBase contract:

```solidity
function checkpoint() external returns (uint256[] memory, uint256[] memory, uint256[] memory, uint256[] memory)
```

The function goes through all currently staked services and checks for their activity KPIs.
As designed, the function is O(n) in its complexity, where n is the number of staked
services. The actual staking limit is 500 services per staking contract. With the recent
Fusaka EVM upgrade being adopted, the hard cap on transaction gas limit is imposed.
Governance action to limit staking number of slots takes roughly a week. During this time,
if a staking contract is misconfigured and has more than 100 slots, there is a risk that
having more number of services staked results in a failure of a checkpoint transaction.
This scenario ultimately leads to all services being staked indefinitely. In time of waiting
for the proposal properly limiting the number of staking contract services, launchers of
staking contracts are urged to configure them with no more than 100 of staking slots.

### 11. `deploy` function

**Severity**: Informative

The following function is implemented in the ServiceRegistry and ServiceRegistryL2
contracts:

```solidity
function deploy(address serviceOwner, uint256 serviceId, address multisigImplementation, bytes memory data) external returns (address multisig)
```

This function is responsible for deploying a service by creating a multisig instance
controlled by the set of service agent instances. When the deployment uses a
`RecoveryModule`-enabled multisig implementation, an additional module is installed to
allow the service multisig to recover ownership in the event that agent instance keys are
accidentally lost.

While this recovery mechanism allows re-obtaining control over the service multisig at the
protocol level, it does not guarantee recoverability for all downstream integrations.
In particular, certain interactions may still rely on the original multisig owner keys rather than
the recovered ownership state.

A notable example is the PolySafe (Gnosis Safe L2) integration used by Polymarket. In this
context, if the original multisig owner key is lost, there is no supported mechanism to
regain effective control over the multisig from Polymarket's perspective, even if
ownership is recovered on-chain via the recovery module. As a consequence, critical
operations such as:

- buying or selling conditional tokens
- future earning Polymarket liquidity rewards

may become permanently inaccessible.

Therefore, although the recovery module provides resilience against agent key loss at the
service level, it does not fully mitigate the risk of loss of functionality for external systems
that bind permissions to the original multisig owner keys.

### 12. `create` function

**Severity**: Low

The following function is implemented in the PolySafeCreatorWithRecoveryModule
contract:

```solidity
function create(address[] memory owners, uint256 threshold, bytes memory data) external returns (address multisig)
```

This function creates PolySafe multisig when deploying the service. Since the `data`
payload in this function consists of signatures, there is a possibility to front-run this
transaction, and the original transaction will fail.

There is no financial benefit of such an attack. However, if this unlikely event takes place
and in order not to set up a separate service, users are advised to engage with the
GnosisSafeSameAddressMultisig contract's `create()` function specific for PolySafes.
This contract function call just sets the already created multisig (that was created by front
running), and service deployment is successful.

### 13. `execTransaction` return value in RecoveryModule and other multisig creating contracts

**Severity**: Low
**Source**: Code4rena 2026-01 Olas audit (submission #S-69)

The following issue affects the RecoveryModule and multisig creation contracts:

The following function is implemented RecoveryModule contract:

```solidity
function recoverAccess(uint256 serviceId) external
```

The following function is implemented in the majority of multisig creating contracts in
contracts/multisigs folder:

```solidity
function create(address[] memory owners, uint256 threshold, bytes memory data) external returns (address multisig)
```

Those functions utilize Safe's execTransaction calls and must revert if they return false on
failure. The current implementation ignores this return value, allowing recovery attempts
or multisig creation to silently fail.

It is straightforward to perform the off-chain check for the recovery module.

For the multisig creating contracts invoked via the create() function during service
deployment, the situation is partial:

- `ServiceManager.deploy()` checks `multisig != address(0)` after `IService(serviceRegistry).deploy(...)` returns (PR #241). This guards against an `IMultisig.create()` implementation that fails entirely and returns the zero address.
- It does NOT guard against the L-11 silent-failure scenario in `PolySafeCreatorWithRecoveryModule.create()`. There, the Safe proxy is deployed and codehash-checked *before* `execTransaction(enableModule)` is invoked, so the returned `multisig` is always non-zero regardless of whether the module-enabling call silently failed. The zero-address check therefore cannot detect the case where the Safe is created without the Recovery Module enabled.

What protects the deployed system today is the Safe v1.3.0 `execTransaction` revert semantics under the deployed parameters: `PolySafeCreatorWithRecoveryModule` calls `execTransaction` with `safeTxGas = 0` and `gasPrice = 0`. Per Safe v1.3.0, when both are zero and the inner call fails, `execTransaction` reverts with `GS013` rather than silently returning `false`. So the only way the call returns is on inner-call success, in which case the returned bool is `true` and ignoring it is a stylistic — not security — issue. This implicit guarantee is parameter-dependent and would not survive a future Safe revision or a different `safeTxGas` / `gasPrice` parameterisation.

Recommendation: for defence-in-depth, either (a) consume the bool explicitly in `PolySafeCreatorWithRecoveryModule.create` and revert on `false`, or (b) add an explicit post-condition check (e.g. confirm the recovery module is enabled via Safe's `getModulesPaginated`).

### 14. `registerAgentsWithSignature` operator whitelist bypass

**Severity**: Low
**Source**: Code4rena 2026-01 Olas audit (submission #S-149)

The following function is implemented in the ServiceManager contract:

```solidity
function registerAgentsWithSignature(address operator, uint256 serviceId, address[] memory agentInstances, uint32[] memory agentIds, bytes memory signature) external payable returns (bool success)
```

This issue reports that non-whitelisted operators could potentially register agents via
registerAgentsWithSignature when the service owner has an operator whitelist enabled.
This bypass could allow unauthorized operators to bind agent instances to a service.

This is solely based on service owner responsibility and we don't expect any misbehavior
against self. The service owner is the party that configures the whitelist and controls
registration. An operator exploiting this would require the service owner to have provided
or approved the signature in the first place.

### 15. `registerAgentsWithSignature` missing msg.value validation

**Severity**: Low
**Source**: Code4rena 2026-01 Olas audit (submission #S-1175)

The following function is implemented in the ServiceManager contract:

```solidity
function registerAgentsWithSignature(address operator, uint256 serviceId, address[] memory agentInstances, uint32[] memory agentIds, bytes memory signature) external payable returns (bool success)
```

The forwarded value depends on the service's bond token:

- **Token-secured services** (custom ERC20 bond): `registerAgentsWithSignature` forwards
  `{value: agentInstances.length * BOND_WRAPPER}` (i.e. `length * 1 wei`) to
  `ServiceRegistry.registerAgents`. Any excess `msg.value` above this constant is
  unrefunded and trapped permanently in `ServiceManager`, since no refund or withdrawal
  mechanism exists.
- **Native (ETH-secured) services**: `registerAgentsWithSignature` forwards
  `{value: msg.value}` directly. The downstream check
  `if (msg.value != totalBond) revert IncorrectAgentBondingValue(...)` in
  `ServiceRegistry.registerAgents` enforces an exact match against the sum of stored
  `agentParams.bond`, so excess simply causes a revert — no trapping.

The trapping case is therefore confined to the token-secured signature path. It does not
enable theft or privilege escalation; it introduces a locked ETH risk where users may
unintentionally overpay the wrapper amount and permanently lose the difference.

This is not an exploitable vulnerability but represents improper input validation that can
result in permanent ETH lock on the token-secured signature path. The
registerAgentsWithSignature() function could be corrected by adding an explicit
`msg.value` check that mirrors the per-service branch logic. Note: One of the duplicate
submissions (#S-1175) was assessed as out of scope per the Known Issues section
regarding misconfigured registration from users.

### 16. `slash` mechanism abuse by service owner

**Severity**: Low
**Source**: Code4rena 2026-01 Olas audit (submission #S-430)

The following function is implemented in the ServiceRegistry and ServiceRegistryL2
contracts:

```solidity
function slash(address[] memory agentInstances, uint96[] memory amounts, uint256 serviceId) external returns (bool success)
```

This issue affects the interaction between service owners, the multisig module system,
and the ServiceRegistry slash mechanism.

The protocol is permissionless, and thus the decision to engage in a specific service is
solely on the service owner and operators. There are several ways to install any number
of modules while the service owner is the owner of the multisig. It cannot be defined
which modules to check on. Verifying this off-chain is much easier and free of charge.

However, even if operators are slashed, the funds are locked on the ServiceRegistry
contract itself, and could only be drained by the DAO. At that point the DAO will reimburse
operators. This attack does not have any economical benefit for the service owner.

### 17. `registerAgentsWithSignature` missing deadline and maximum bond parameters

**Severity**: Low
**Source**: Code4rena 2026-01 Olas audit (submissions #S-858, #S-862)

The following function is implemented in the ServiceManager contract:

```solidity
function registerAgentsWithSignature(address operator, uint256 serviceId, address[] memory agentInstances, uint32[] memory agentIds, bytes memory signature) external payable returns (bool success)
```

The operator can always set token approval to zero, and thus even with a valid signature
the register function is going to fail. However, there could be a scenario where an
operator is required to register to another service owner and once again provides
approval to the ServiceRegistryTokenUtility. Then, the previous service owner can utilize
the non-expiring signature to front-run and perform registration and utilize the newly
provided approval, despite the approval being zero previously.

As for the maximum bond signature, there are no deadlines for a signature provided by
the operator to the service owner. If a user has a higher approval and/or different token
approval in the future, a delayed registration via registerAgentsWithSignature could
possibly affect operators.

### 18. `registerAgents` agent instance registration DoS

**Severity**: Low
**Source**: Code4rena 2026-01 Olas audit (submission #S-901)

This issue affects the agent instance registration logic in ServiceRegistry.

```solidity
function registerAgents(address operator, uint256 serviceId, address[] memory agentInstances, uint32[] memory agentIds) external payable
```

An agent instance is just an address that can be swapped with an infinite number of
others. However, this is a legitimate issue, because the DoS can be sustained at a very
cheap rate considering service creation is permissionless. Although it is technically true
that an agent instance can be repeatedly swapped, the same argument also applies
where a malicious user can theoretically infinitely DoS an agent registration.

Medium severity was proposed but low is appropriate here considering this behavior is
likely not incentivized due to gas costs. Ultimately this is not an issue for the protocol at
all due to the unlimited number of addresses. Trying to control or whitelist all of them is
something blockchain was not created for.

### 19. `slash` and proportional `RewardDistributionType` split

**Severity**: Informative
**Source**: Code4rena 2026-01 Olas audit (submission #S-885)

The following function is implemented in the ServiceRegistry and ServiceRegistryL2
contracts:

```solidity
function slash(address[] memory agentInstances, uint96[] memory amounts, uint256 serviceId) external returns (bool success)
```

It allows service multisig to slash operator bonds for misbehaving agent instances.

The following function is implemented in the StakingBase contract:

```solidity
function _claim(uint256 serviceId, bool execCheckPoint) internal returns (uint256 reward)
```

This function claims accumulated rewards for a specified `serviceId`. If proportional
reward type is selected for the staking contract, each operator is assigned an equal
portion of the reward, under the assumption that each has deposited the same bond
amount.

However, some of the operator bonds could be slashed. It is reported that slashing must
be taken into consideration. The mitigation step would include the change of
`_getRewardReceiversAndAmounts()` function so that when the distribution type is
Proportional, the function queries the actual bond amounts for each operator. Operators
with reduced or zero bonds (due to slashing) should receive proportionally less or no
rewards. This ensures accurate and fair distribution.

At the same time, slashing is done for the agent instance misbehaving, and slashed funds
are withheld by the protocol, specifically by the ServiceRegistry(L2) contracts. If an agent
instance continues to perform its staking routines - those need to be rewarded for
accordingly. Thus it is not considered to be an issue for the protocol, and the fix is not
required.

### 20. `checkpoint` function during absence of rewards

**Severity**: Informative
**Source**: Code4rena 2026-01 Olas audit (submission #S-763)

The following function is implemented in the StakingBase contract:

```solidity
function checkpoint() external returns (uint256[] memory, uint256[] memory, uint256[] memory, uint256[] memory)
```

The function goes through all currently staked services and checks for their activity KPIs.
A time manipulation vulnerability allows inactive services to earn rewards for periods they
provided no service. When `availableRewards` is zero, checkpoint operations are
skipped, creating unmeasured time gaps that services can exploit by becoming active
only when rewards become available again.

It is recommended to separate the check of activity from reward distribution by
maintaining activity state regardless of reward availability. However, the protocol
maintains staking rewards, and if cancelled, no such situation is possible. Also, these
actions could be prevented by ensuring at least wei levels of tokens within the staking
contracts, which is easy to do considering reward deposits are permissionless.

**Fix scope.** Fixed in source in [PR #339](https://github.com/valory-xyz/autonolas-registries/pull/339) for new instances: the first checkpoint after an empty-reserve
refill establishes a fresh baseline without rewarding the preceding interval, unless a checkpoint or initialization
already established the measurement starting point at the refill timestamp. Existing immutable instances require migration.

### 21. `calculateStakingLastReward` rounding dust

**Severity**: Informative

The following function is implemented in the StakingBase contract:

```solidity
function calculateStakingLastReward(uint256 serviceId) external view returns (uint256 reward)
```

The checkpoint() function distributes rounding dust (up to numServices - 1 wei) to the service at
index 0 in the staked services set (line 1002-1004). However, the calculateStakingLastReward()
view function (line 1146) does not account for this bonus when computing the expected reward.

The impact is cosmetic: the view function shows a slightly lower reward than what is actually
distributed during the checkpoint. The discrepancy is at most numServices - 1 wei, which is
negligible in practice.

No fix is required, but callers of calculateStakingLastReward() should be aware that the actual
reward for the first staked service may be marginally higher than reported.

### 22. `ServiceRegistry` `registerAgents` / `update` / `activateRegistration` missing reentrancy guard

**Severity**: Low
**Source**: Internal audit 15 (Stream B Low) — re-verified in internal audit 17

The following functions on `ServiceRegistry` and `ServiceRegistryL2` do not carry an inline
`_locked` reentrancy block:

```solidity
function update(address serviceOwner, bytes32 configHash, uint32[] memory agentIds, AgentParams[] memory agentParams, uint32 threshold, uint256 serviceId) external returns (bool success)
function activateRegistration(address serviceOwner, uint256 serviceId) external payable returns (bool success)
function registerAgents(address operator, uint256 serviceId, address[] memory agentInstances, uint32[] memory agentIds) external payable returns (bool success)
```

By contrast, `create`, `deploy`, `terminate`, `unbond`, and `drain` on the same contract are
each wrapped in an inline `if (_locked > 1) revert ReentrancyGuard(); _locked = 2;` /
`_locked = 1;` block.

The mitigation is role-based, not code-level: every call to these three functions must come
from the address holding the `manager` role on the registry (enforced by the
`ManagerOnly` check at the top of each function). On all production deployments the
`manager` role is set to `ServiceManager`, and the `ServiceManager` periphery wraps every
externally callable entry point in its own `_locked` guard (see `ServiceManager.sol`
`update`, `activateRegistration`, `registerAgents`, `registerAgentsWithSignature`). So in
practice the reentrancy surface is closed by the manager-side lock.

This entry documents the residual risk that any future deployment which assigns the
`manager` role to a contract that does NOT carry an analogous reentrancy lock would
re-open the path. Operational guidance: the `manager` role on `ServiceRegistry` /
`ServiceRegistryL2` should always be held by a contract with an equivalent inline
`_locked` guard on every state-mutating external. This is the case for the Timelock-
managed `ServiceManager` deployed today.

### 23. `deploy` same-address multisig takeover (RecoveryModule)

**Severity**: High
**Source**: Immunefi report 81064

A service that is `terminate()`d and `unbond()`ed returns to `PreRegistration` while the
registry keeps its `multisig` pointer — the Agent Safe (and its funds) persists. Before this
fix, `deploy()` did not enforce that a multisig belongs to a single service, so via the
`GnosisSafeSameAddressMultisig` adapter an unprivileged attacker could adopt a parked,
recovery-enabled victim Safe:

1. `create` an attacker service and `registerAgents` with the victim Safe's (now free) owners;
2. `deploy(attackerService, GnosisSafeSameAddressMultisig, victimSafe)` — the adapter verifies
   owners/threshold/proxy-code-hash against the real victim Safe and the ServiceManager bound it
   to the attacker's service;
3. `terminate` → `unbond` → `RecoveryModule.recoverAccess(attackerService)` makes the attacker
   the sole owner of the victim Safe, which is then drained.

Mitigation: `ServiceManager` now enforces a permanent 1:1 multisig↔service binding. `deploy()`
records `mapMultisigServiceIds[multisig]` and reverts `MultisigAlreadyBound` when the multisig is
already claimed by a different service; it releases the previous binding on a genuine move and is
a no-op on a same-address redeploy. A permissionless, idempotent `bindMultisig(uint256[])`
back-fills the binding for already-deployed services without a redeploy.

```solidity
uint256 boundServiceId = mapMultisigServiceIds[multisig];
if (boundServiceId != serviceId) {
    if (boundServiceId != 0) {
        revert MultisigAlreadyBound(multisig, boundServiceId, serviceId);
    }
    mapMultisigServiceIds[multisig] = serviceId;
    // ... release the service's previous binding on a genuine move
}
```

- Contract: [ServiceManager](../contracts/ServiceManager.sol) (`deploy`, `bindMultisig`, `MultisigAlreadyBound`)
- Tests: [ServiceManagerMultisigBinding.t.sol](../test/ServiceManagerMultisigBinding.t.sol)
- Back-fill + audit tooling: [scripts/multisig_binding](../scripts/multisig_binding)

The fixed implementation is deployed behind the `ServiceManagerProxy` on Ethereum and all
supported L2s (see [configuration.json](./configuration.json)), and the binding was back-filled
across the existing fleet.

**Accepted, not fixed in code: the binding is released on a genuine migration.** When a service
legitimately moves to a new multisig, `deploy()` clears the previous entry — the service really
has moved, so keeping the old claim would block the new one. A multisig a service has migrated
away from is therefore no longer bound to anything, and the 1:1 binding is not what protects it
from that point on. This is by design and no code change is planned.

The control is operational rather than contract-level: **a service multisig is emptied before it
is released.** Service operators should treat migration the same way — move the assets out as
part of the migration, and do not leave value in a multisig the service no longer points at.
A Safe left funded after its service has moved on is outside what this item's fix covers.

**A second residual: the recovery module does not read the binding.** `RecoveryModule.recoverAccess()`
authorises on three facts only — the caller owns the service NFT, the service is in `PreRegistration`, and
its recorded `multisig` is non-zero:

```solidity
address serviceOwner = IServiceRegistry(serviceRegistry).ownerOf(serviceId);
if (msg.sender != serviceOwner) revert OwnerOnly(msg.sender, serviceOwner);
(, address multisig, , , , , state) = IServiceRegistry(serviceRegistry).mapServices(serviceId);
if (state != ServiceState.PreRegistration) revert WrongServiceState(uint8(state), serviceId);
if (multisig == address(0)) revert ZeroAddress();
```

`mapMultisigServiceIds` is never consulted. The binding therefore constrains `deploy()` but not recovery,
so if two service Ids ever pointed at one Safe — one live, one a stale `PreRegistration` alias — the alias
owner could recover a Safe in active use. Unlike the migration residual above, the victim Safe cannot be
emptied first, so the operational control does not reach this case.

**No such Safe exists.** A sweep of every `ServiceRegistry` deployment across the eight supported chains
found **no multisig referenced by more than one service Id** among 5,187 services, and new ones cannot
form: `deploy()` reverts `MultisigAlreadyBound`, and every same-address multisig implementation — the only
route to pointing a service at a pre-existing Safe — reads `0` in `mapMultisigs` on every chain. The gap is
recorded because it is a real difference between what the binding is described as guaranteeing and what it
guarantees, not because it is currently reachable.

**Mitigation.** Have `recoverAccess()` require `mapMultisigServiceIds[multisig]` to be either `serviceId`
or zero, so the 1:1 binding covers the recovery path as well as the deploy path.

### 24. Safe proxy-hash validation checks proxy shape, not singleton identity

**Severity**: Informative
**Source**: internal review

`GnosisSafeSameAddressMultisig` and `StakingBase` validate a service multisig by comparing the
account's `codehash` against a configured `proxyHash`:

```solidity
if (proxyHash != multisigProxyHash) {
    revert UnauthorizedMultisig(multisig);
}
```

```solidity
bytes32 multisigProxyHash = service.multisig.codehash;
if (proxyHash != multisigProxyHash) {
    revert UnauthorizedMultisig(service.multisig);
}
```

That comparison establishes *"this account holds Safe-proxy bytecode"*. It does **not** establish
*"this proxy delegates to the canonical Safe singleton"*, for two reasons:

1. **The singleton is not part of the code.** A Safe proxy stores its singleton in storage slot 0 and
   loads it at run time; the proxy's runtime bytecode contains an address *mask* (`PUSH20 0xff…ff`)
   and an `SLOAD(0)`, not the singleton address. Every proxy produced from a given factory therefore
   has byte-identical runtime code, and an identical `codehash`, whatever singleton it points at.
2. **The factory does not constrain the singleton.** `GnosisSafeProxyFactory.createProxyWithNonce(address
   _singleton, bytes initializer, uint256 saltNonce)` takes the singleton as a caller-supplied
   parameter on a permissionless factory. "Deployed by the canonical Safe factory" therefore implies
   nothing about where a proxy delegates.

**Why this is not exploitable.** Singleton identity is guaranteed upstream, by construction, rather
than by the `proxyHash` comparison. `service.multisig` is only ever assigned from the return value of
`IMultisig(implementation).create(...)`, over the implementations whitelisted in `mapMultisigs`, and
every whitelisted implementation *builds* the multisig itself against its own pinned constants:

| Implementation | What pins the singleton | Returns a caller-supplied address? |
|---|---|---|
| `GnosisSafeMultisig` | `immutable gnosisSafe` + `immutable gnosisSafeProxyFactory`, passed to `createProxyWithNonce` | No — always a fresh proxy |
| `SafeMultisigWithRecoveryModule` | `immutable safe` + `immutable safeProxyFactory` | No — always a fresh proxy |
| `PolySafeCreatorWithRecoveryModule` | `immutable polySafeProxyFactory` + `immutable polySafeProxyBytecodeHash`, address computed deterministically | No — always a fresh proxy |
| `RecoveryModule.create` | reads `multisig` from the **deploying service's own** `mapServices(serviceId)` and requires the supplied owners to equal that service's registered agent instances | No — re-verification only |
| `GnosisSafeSameAddressMultisig` / `PolySafeSameAddressMultisig` | — | **Yes** — but both are de-whitelisted on every supported chain (see the note in [README](../README.md)) |

So a proxy carrying a non-canonical singleton can be created by anyone at any time, and there is no
function that will accept it as a service multisig.

**Why it is worth recording.** The load-bearing control is the pinned `immutable` in each creating
implementation, not the `proxyHash` check — and that is not obvious from reading either call site. A
future multisig implementation that adopts a **caller-supplied** multisig address would restore the
gap, and whoever writes it may reasonably assume the existing `proxyHash` comparison already covers
implementation identity. It does not.

**Guidance.** Any multisig implementation added to `mapMultisigs` that accepts a caller-supplied
multisig address must validate the singleton explicitly — read the implementation slot (or call
`masterCopy()`) and compare it against an approved singleton — in addition to the `codehash` check.
`proxyHash` alone will not do it. This requirement is also recorded as a comment at both `proxyHash`
comparison sites (`GnosisSafeSameAddressMultisig`, `StakingBase`), because the person who would
reintroduce the gap is writing a new implementation rather than reading this list.

**The de-whitelisting is load-bearing for two entries.** Both this item and item 23 (`deploy`
same-address multisig takeover) currently rest on the same state: `mapMultisigs` returning `false`
for `GnosisSafeSameAddressMultisig` and `PolySafeSameAddressMultisig`. That is a governance-mutable
flag, not a code property. Re-whitelisting either implementation would reopen **both** items
simultaneously, so such a proposal should be treated as a security change gated on the singleton
validation above landing first — not as a configuration tweak.

- Contracts: [GnosisSafeSameAddressMultisig](../contracts/multisigs/GnosisSafeSameAddressMultisig.sol), [StakingBase](../contracts/staking/StakingBase.sol), [GnosisSafeMultisig](../contracts/multisigs/GnosisSafeMultisig.sol), [SafeMultisigWithRecoveryModule](../contracts/multisigs/SafeMultisigWithRecoveryModule.sol), [RecoveryModule](../contracts/multisigs/RecoveryModule.sol)

### 25. ERC-8004 legacy migration overwrites a shared Safe's existing service identity

**Severity**: Low
**Source**: internal review

`IdentityRegistryBridger` keys its Safe→agent mapping by multisig address:
`mapMultisigAgentIds[newMultisig] = agentId`. The permissionless legacy migration path
(`linkServiceIdAgentIds()` → `_updateAgentWallet`) writes that mapping unconditionally. When two legacy
services point at the **same Safe**, the later migration iteration overwrites `mapMultisigAgentIds[Safe]`
with its own `agentId`, so Safe-originated wallet and metadata wrappers (`setAgentWallet` /
`setMetadata`) resolve to whichever service migrated last — even though both service-to-agent records
remain populated.

**No fund loss; identity mis-resolution only.** This is a narrow legacy edge case (two services sharing one
Safe) and affects ERC-8004 identity resolution, not balances or staking accounting. The fix is to handle the
shared-multisig case in the migration — e.g. reject or disambiguate a second service migrating onto a Safe
that already carries a mapping — rather than silently overwriting.

Source code: [IdentityRegistryBridger.sol](../contracts/8004/IdentityRegistryBridger.sol)

### 26. Former service agent can mutate the ERC-8004 identity after final unbond

**Severity**: Low
**Source**: internal review

Final `ServiceRegistry.unbond()` returns the service to `PreRegistration` (when `numAgentInstances == 0`)
and deletes operator attribution (`delete mapAgentInstanceOperators[...]`), but the ERC-8004 side is not
reset: `IdentityRegistryBridger.mapMultisigAgentIds` is left populated (the bridger has no unbond hook). A
former one-agent Safe owner therefore retains authorization to call the bridger's mutating entry points
(`unsetAgentWallet()`, mutable `setMetadata()`) after the service has been fully unbonded and before any
recovery or re-registration.

**Related.** Item 27 is the same shape on a different piece of state: the direct `unbond()` path does
not perform cleanup that the alternative path does — the bridger mapping here, the operator nonce
there. A lifecycle fix to the unbond path should address both rather than one.

**No value at risk; a post-unbond identity-integrity window.** The impact is that a stale actor can mutate
the service's ERC-8004 identity (unset an agent wallet, change metadata) during the post-unbond /
pre-recovery window; scope is the single-agent-Safe case where the former owner still controls the Safe. The
fix is a lifecycle cleanup: clear `mapMultisigAgentIds` (and any wallet links) when the service unbonds to
`PreRegistration`.

Source code: [IdentityRegistryBridger.sol](../contracts/8004/IdentityRegistryBridger.sol), [ServiceRegistry.sol](../contracts/ServiceRegistry.sol)

### 27. Direct unbond leaves a pre-signed unbond authorization replayable

**Severity**: Informative
**Source**: internal review

`ServiceManager.unbondWithSignature()` consumes and increments a per-`(operator|serviceId)` nonce, so a
signature cannot be replayed once used. The **direct** `unbond()` path does not touch
`mapOperatorUnbondNonces`. If an operator signs an `unbondWithSignature` authorization for the current nonce
`N` and that signature is never consumed — because the service owner instead calls the direct `unbond()` —
the nonce stays at `N`. After the service is reactivated and the operator re-registers instances, the old
signature (still valid for nonce `N`, same `operator` / `serviceOwner` / `serviceId`) can be replayed to
unbond the operator's new instances without fresh consent.

**Related.** Item 26 is the same shape on a different piece of state — see the note there.

**No fund loss; operator-avoidable stale-consent edge.** Unbonding returns the operator's own bond to the
operator; the harm is a forced unbond of instances registered post-reactivation, a griefing / stale-consent
issue with a narrow precondition (a pre-signed, unused authorization plus re-registration of the same
`serviceId` under the same owner). Operators avoid it by not pre-signing an unbond they do not intend to have
executed. A future revision could advance the same nonce on the direct `unbond()` path, invalidating any
outstanding signed authorization.

Source code: [ServiceManager.sol](../contracts/ServiceManager.sol)

### 28. Direct registration leaves a pre-signed registration authorization replayable

**Severity**: Informative
**Source**: internal review

The same shape as item 27, on the registration side rather than the unbond side.
`ServiceManager.registerAgentsWithSignature()` reads and increments
`mapOperatorRegisterAgentsNonces[(operator | serviceId)]`; the **direct** `registerAgents()` path does not
touch it. An operator authorization signed for nonce `N` and never consumed — because registration happened
directly instead — therefore stays valid across terminate / unbond / reset and reactivation, and the service
owner can replay it to re-enrol that operator without fresh consent.

It grades above item 27 for one reason: unbonding *returns* a bond, whereas this path *takes* one. The
signed hash covers `(operator, serviceOwner, serviceId, agentInstances, agentIds, nonce)` and **does not
commit to a bond amount**, so a replay after a reset draws whatever bond is configured at that point,
limited only by the operator's standing ERC20 allowance — which may exceed what they agreed to when signing.

**Related.** Item 27 is the same asymmetry on `mapOperatorUnbondNonces`.

**Mitigation.** Advance `mapOperatorRegisterAgentsNonces` on the direct `registerAgents()` path as well, so
an unused authorization cannot outlive the state it was signed against — the same one-line change item 27
recommends, applied to the second nonce. Both live in `ServiceManager`, so neither needs a registry change.
Separately, binding the bond amount into the signed hash would remove the "bond may have risen since
signing" exposure, which an operator cannot otherwise avoid except by managing allowances.

For the separate limitation on which service terms are signed, see [item 38](#38-signed-registration-does-not-bind-service-composition).

### 29. Agent instance addresses are neither validated nor proven controlled

**Severity**: Low
**Source**: internal review

`ServiceRegistry.registerAgents` asserts only that an instance differs from the operator and is not already
engaged:

```solidity
if (operator == agentInstance) { revert WrongOperator(serviceId); }
...
if (mapAgentInstanceOperators[agentInstance] != address(0)) {
    revert AgentInstanceRegistered(mapAgentInstanceOperators[agentInstance]);
}
```

There is no check that the address is usable as a Safe owner, and nothing anywhere requires an instance to
demonstrate control of its key — `registerAgentsWithSignature` verifies the signature against the
**operator**, never against the instances. Registered addresses are counted toward capacity and can trip the
service into `FinishedRegistration`, after which Safe setup decides the outcome:

- `address(0)` and Safe's `SENTINEL_OWNERS` (`address(0x1)`) are rejected by `setupOwners` with `GS203`, so
  the service cannot deploy and, once terminated, sits in `TerminatedBonded` until the registering operator
  unbonds.
- A precompile such as `address(0x2)`, or any ordinary address whose key nobody holds, passes every one of
  Safe's owner conditions. The Safe then **deploys normally** and is owned by an address that cannot sign,
  so on a single-slot service with threshold one, any value later sent to it is unrecoverable — the standard
  multisig creator installs no recovery module.

The second case is the reason a blocklist is not a fix: rejecting the known-special addresses closes the
deployment-refusal half and leaves the unsignable-Safe half untouched, since it works with an arbitrary
uncontrolled address.

**The occupancy map also runs in the opposite direction.** `mapAgentInstanceOperators` is global, and
`registerAgents` rejects an *operator* that is already recorded as an instance anywhere:

```solidity
// Operator address must not be used as an agent instance anywhere else
if (mapAgentInstanceOperators[operator] != address(0)) { revert WrongOperator(serviceId); }
```

So registering a third party's address as an agent instance in an unrelated service permanently prevents
that address from ever acting as an operator, for as long as the registering operator declines to unbond.
Where the address is a fixed, publicly known protocol contract that registers services on users' behalf,
this blocks that contract's whole workflow rather than one service — a denial that costs the attacker one
registration and a bond they simply never reclaim. The same absence of validation is the cause; only the
direction differs.

**Configuration is the control, and it is usually unset.** A service that has not configured an
`OperatorWhitelist` accepts *any* address as an operator, and in practice almost no service sets one. The
protocol assumes services are configured with addresses their owners control; asserting proof of control
on-chain is deliberately out of scope.

**Mitigation.** Service owners should set an `OperatorWhitelist` and enable it
(`setOperatorsCheck` / `setOperatorsStatuses`), which is the intended control over who may register
instances — note that `isOperatorWhitelisted` returns `true` unconditionally until the per-service check
flag is enabled, so adding entries alone is not sufficient. On a future `ServiceManager` revision, rejecting
`address(0)`, `SENTINEL_OWNERS` and the precompile range before forwarding to the registry would remove the
accidental cases cheaply; it should be assessed against existing flows first, since it narrows what is
registrable.

### 30. PolySafe creation can be front-run, stranding the intended service identity

**Severity**: Low
**Source**: internal review

`PolySafeCreatorWithRecoveryModule.create()` is `external` with no caller restriction, and the address it
produces derives solely from `owners[0]`:

```solidity
multisig = IPolySafeProxyFactory(polySafeProxyFactory).computeProxyAddress(owners[0]);
if (multisig.code.length > 0) {
    revert MultisigAlreadyExists(multisig);
}
```

The signatures carried in `data` are consumed by the proxy factory and the Safe, neither of which is aware
of who relayed them, so a copied `deploy()` payload reproduces exactly the same address for anyone. Once an
observer's transaction lands first, the service's own `deploy()` reverts `MultisigAlreadyExists` and the
service remains in `FinishedRegistration` with no multisig recorded. `PolySafeSameAddressMultisig` is not a
whitelisted creator, so the already-deployed Safe cannot be bound to the service afterwards.

**The attacker gains nothing** — the Safe is created with the intended owner and the recovery module
enabled, exactly as the service wanted — and the service can still deploy an ordinary Safe. What is lost is
the deterministic, owner-derived PolySafe identity and anything that depended on it. The cost to grief is
one transaction.

**Mitigation.** Where the PolySafe creator is no longer in use, removing it from the registry's whitelisted
multisig implementations closes this outright with no code change. Otherwise, restrict `create()` to the
caller permitted to use it, or make a pre-existing Safe at the computed address usable rather than fatal —
the checks needed to verify it matches the expected owner, threshold and codehash are already performed
further down the same function.

### 31. `RecoveryModule.recoverAccess` fails when the service owner is already the last Safe owner

**Severity**: Low
**Source**: internal review

`recoverAccess()` removes every Safe owner but the last, then unconditionally swaps that last one for the
caller:

```solidity
payload = abi.encodeCall(IMultisig.swapOwner, (SENTINEL_ADDRESS, multisigOwners[numOwners - 1], msg.sender));
```

Safe's `swapOwner` requires `owners[newOwner] == address(0)` (`GS204`, no duplicate owners), so when the
service owner is already that last owner the call reverts. Because every payload is concatenated into a
single `multiSend` executed as one `execTransactionFromModule` delegatecall, the revert unwinds the owner
removals with it and the Safe is left exactly as it was. Only the last position triggers this — an owner
appearing earlier is removed by the loop first, after which the swap succeeds.

Nothing prevents the configuration: `registerAgents` compares an agent instance against the **operator**,
never against the service owner, so a service owner may legitimately be an agent instance and therefore a
Safe owner.

The consequence is narrow but lands badly: while the threshold can still be met the owner controls the Safe
directly and never needs the module, so this surfaces precisely when recovery is the remaining option —
threshold above one and the other instances unavailable.

**Mitigation.** Handle the case explicitly: when the caller is already the last owner, the swap is
unnecessary, so remove the others and set the threshold to one instead. More generally the routine assumes
the caller is not among the current owners, which the registry does not guarantee — a membership check
before building the payload covers this and any future change in owner ordering.

### 32. Staking instance verification is performed once and never revisited

**Severity**: Informative
**Source**: internal review

`StakingFactory.verifyInstanceAndGetEmissionsAmount` deliberately does not re-verify an instance that is
already enabled:

```solidity
// An already verified proxy instance should not be re-verified
// DAO governance might have changed verification rules in the mean-time which would render the instance unusable
bool isEnabled = mapInstanceParams[instance].isEnabled;
```

This is an intentional stability guarantee: instances created under one set of rules keep working when the
rules later tighten, rather than being stranded by a governance change they had no part in. The consequence
is the flip side of the same property — an instance created while `implementationsCheck` was disabled
remains emission-eligible afterwards, even though the same instance could not be created under the current
rules.

Recorded because the trade-off is not otherwise visible from the code: verification state is a
point-in-time fact, not a continuing one, and any reasoning about what is currently allowed should not be
applied backwards to instances that already exist.

**What gates emissions is vote weighting, not this flag.** `isEnabled` records that an instance was created
through the factory and verified at that time; it was never intended to be the authorisation for receiving
OLAS. Whether an instance is funded is decided by whether governance has voted weight to it in
`VoteWeighting`, and by that weight clearing the epoch's `minStakingWeight` threshold — so an instance
created under looser rules is inert until governance chooses to fund it. Reading `isEnabled`, or
`verifyInstanceAndGetEmissionsAmount` returning a non-zero limit, as permission to receive emissions is a
misreading of where the control sits.

**Mitigation.** None recommended — re-verification would strand existing instances, which is the outcome
the comment above exists to prevent. When tightening verification rules, treat existing enabled instances as
grandfathered and, if a specific instance must be excluded, disable it explicitly rather than assuming a
rules change reaches it.

### 33. Staking snapshots are suppressed while the reward reserve is empty

**Severity**: Low
**Source**: internal review

`StakingBase._calculateStakingRewards` gates its entire snapshot and eligibility block on the reserve being
non-empty:

```solidity
if (size > 0 && block.timestamp - tsCheckpointLast >= livenessPeriod && lastAvailableRewards > 0) {
```

While `availableRewards` is zero the block is skipped, so `tsCheckpoint` is not advanced and no per-service
nonce baseline is refreshed. The instance is not merely paying nothing — it stops observing.

When the reserve is later replenished, the next permissionless `checkpoint()` compares current nonces
against a baseline taken *before* the outage, over a `ts` that spans the whole unfunded period. A service
that was continuously active is then measured across time during which no activity could have been
credited, and its liveness ratio is diluted accordingly. Repeated across `maxNumInactivityPeriods` this can
evict a service whose only fault was remaining staked through an unfunded stretch.

The effect is sharper for activity checkers that compare two counters. `MechActivityChecker` additionally
requires `diffRequestsCounts <= diffNonces`, so a stale baseline can also make an ordinary batched delivery
look inconsistent rather than merely sparse.

**Mitigation.** Establish fresh counter baselines and a new measurement timestamp after an empty reserve is
refilled, without distributing rewards or changing accumulated inactivity.

**Fix scope.** Fixed in source in [PR #339](https://github.com/valory-xyz/autonolas-registries/pull/339) for new instances: the first checkpoint after refill performs
this re-baseline unless a checkpoint or initialization already established the measurement starting point at the
refill timestamp. Existing immutable instances require migration.

### 34. `RecoveryModule.create` accepts a Safe that has no recovery module enabled

**Severity**: Low
**Source**: internal review

`RecoveryModule.create()` validates the returned Safe's owner array and threshold against the registered
agent set, and nothing else. There is no `isModuleEnabled` check anywhere in the contract — enabling is a
separate, explicitly manual step:

```solidity
/// For enabling module after multisig is created use direct native Safe enableModule() function call.
function enableModule() external {
```

A service first deployed through `GnosisSafeMultisig` therefore retains a plain Safe, and a later
redeployment through `RecoveryModule.create()` accepts it: owners and threshold still match, so
`ServiceRegistry.deploy()` records the service as `Deployed`. The registry's state now implies a recovery
path that does not exist, and a later `recoverAccess()` reverts (`GS104` on Safe v1.3.0) because the module
was never enabled. If the agent keys become unavailable, the retained Safe and anything it holds or is
authorised for stay inaccessible.

Nobody else can cause this — it follows from the service's own deployment history — but it is invisible
from the registry, which is the reason for recording it.

**Mitigation.** Require `isModuleEnabled(address(this))` on the returned Safe in `create()`, or enable the
module as part of the same call, so that a service recorded as deployed through the recovery-enabled
creator actually has the module. Operators redeploying an existing service through `RecoveryModule` should
verify `isModuleEnabled` on the Safe directly rather than inferring it from the service state.

### 35. Service multisig creation accepts a caller-supplied fallback handler

**Severity**: Informative
**Source**: internal review

Both whitelisted multisig creators take the Safe setup parameters from caller-supplied `data`.
`SafeMultisigWithRecoveryModule.create()` decodes a fallback handler and a nonce:

```solidity
(fallbackHandler, nonce) = abi.decode(data, (address, uint256));
bytes memory safeParams = abi.encodeWithSelector(SAFE_SETUP_SELECTOR, owners, threshold, recoveryModule,
    payload, fallbackHandler, address(0), 0, payable(address(0)));
```

and `GnosisSafeMultisig.create()` has always done the same, additionally passing a caller-supplied
`to`/`payload` pair that Safe `setup` delegatecalls. Neither validates the handler against an allowlist.

A Safe delegatecalls its fallback handler, so a handler installed this way executes in the Safe's context
and can make the Safe issue calls without an owner-signed Safe transaction.

**This is by design.** The service owner supplies the deploy payload for their own service, and a Safe is
the owner's to configure — the protocol does not constrain how an owner sets up a wallet they control. It is
recorded because the consequence is not local to the moment of creation: the handler persists, so anyone
receiving a service — through transfer, sale, or `RecoveryModule.recoverAccess` — inherits whatever handler
the previous owner installed, along with its authority over the Safe.

**Mitigation.** None at the contract level. Anyone acquiring an existing service should read the Safe's
fallback handler (and its enabled modules) before treating it as theirs, exactly as they would for any Safe
acquired from a third party. Front-ends that create services should pass the standard compatibility handler
or the zero address rather than accepting an arbitrary value from the user.

### 36. Agent Ids on the L2 service registry are signalling values, not credentials

**Severity**: Informative
**Source**: internal review

`ServiceRegistryL2` validates `agentIds` for shape only — non-empty, matched in length to `agentParams`,
and strictly ascending:

```solidity
if (agentIds.length == 0 || agentIds.length != agentParams.length) revert WrongArrayLength(...);
...
if (agentIds[i] < (lastId + 1)) revert WrongAgentId(agentIds[i]);
```

There is no agent registry on L2 to validate them against, so an id recorded there asserts nothing about
the canonical agent of the same number on Ethereum. Any caller can register a service declaring any ids.

**This is by design.** L2 agent Ids exist to signal which agent a service intends to run, and the convention
that they mirror mainnet ids is one a deployer may choose to follow rather than one the registry enforces.
It is recorded because the value looks like an identifier and is easy to read as one.

The consequence lands on anything that gates on them. `StakingBase.stake()` compares a service's declared
`agentIds` against the staking contract's configured ids and nothing else, so declaring the expected id is
sufficient to satisfy that check — the check confirms a declaration, not an identity.

**Mitigation.** None at the contract level. A staking programme or integration that needs to constrain
*which* agents participate should gate on something verifiable on the chain it runs on — the multisig proxy
codehash, the activity checker, or an explicit allowlist — and should not treat an L2 agent Id as evidence
of the mainnet agent it names.

### 37. Failed activity-counter read replaces a service's saved baseline

**Severity**: Low
**Source**: internal review

`StakingBase` reads each service's activity counters during a funded checkpoint. If the counter read
fails, the current counters remain an empty array, which is then stored over the service's previous
baseline. A subsequent checkpoint therefore has no usable baseline for measuring that service's activity.

A failed read can cause the affected service to be scored inactive. Repeated failures can accumulate
inactivity and eventually trigger eviction when the configured inactivity limit is exceeded. Even when reads
recover, the first successful read can still be scored inactive because the saved baseline is empty.
Previously accrued rewards remain claimable.

No third-party trigger was demonstrated in the investigated scope; this does not establish the absence of
every possible trigger.

**Mitigation.** Preserve stored counters after a failed read, mark the baseline missing, and use the first
successful read only to establish a fresh baseline.

**Fix scope.** Fixed in source in [PR #339](https://github.com/valory-xyz/autonolas-registries/pull/339) for new instances. Persistent failed reads still count as
inactivity during normal funded checkpoints; the fix prevents baseline loss and the additional inactivity
penalty on recovery. Recovery reads neither add nor reset accumulated inactivity; subsequent failed reads
continue to increase it. Existing immutable instances require migration.

### 38. Signed registration does not bind service composition

**Severity**: Informative
**Source**: internal review

A `RegisterAgents` authorization binds the operator, service owner, service ID, agent instances and
IDs, bond token, maximum bond, deadline, and nonce. It does not bind the Safe threshold or the
per-agent slot configuration in `agentParams`. The service owner controls those settings while the
service is in `PreRegistration`. Changing them does not by itself invalidate an outstanding
registration signature. The Safe created at first deployment reflects the configuration then in
force, so the operator's control of the Safe may differ from what it expected when signing.

Registering agent instances and posting a bond do not by themselves give the operator control of
the service Safe. Control depends on the deployed Safe's owners and signing threshold.

**Related.** [Item 28](#28-direct-registration-leaves-a-pre-signed-registration-authorization-replayable)
discusses a separate registration nonce and bond issue.
