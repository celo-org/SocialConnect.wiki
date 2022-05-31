# Oblivious Decentralized Identifier Service (ODIS)

👇 _Exact replica from [Oblivious Decentralized Identifier Service (ODIS) docs](https://docs.celo.org/celo-codebase/protocol/odis) to have have all sources in a single place (for editing purposes)_

The Oblivious Decentralized Identifier Service (ODIS) allows for privacy preserving [phone number mappings](/celo-codebase/protocol/odis/use-cases/phone-number-privacy), [password hardening](/celo-codebase/protocol/odis/use-cases/key-hardening), and other use cases by implementing a rate limited oblivious pseudorandom function (OPRF).
Essentially, it is a service that allows users to compute a limited number of hashes (i.e. PRF evaluations), without letting the service see the data being hashed.
Many useful applications are built on top of this primitive, such as privacy protected phone number mappings, password hardening, and [captchas for bot detection](https://privacypass.github.io/).

## Distributed key generation

For the sake of user privacy and security, no single party should have the ability to unilaterally compute the OPRF function.
To ensure this, ODIS was designed to be decentralized across a set of reputable participants.
Before ODIS was deployed, a set of operators participated in a Distributed Key Generation (DKG) ceremony to generate shared secret, with its pieces split between the operators.
Details of the DKG setup can be found [in the Celo Threshold BLS repository](https://github.com/celo-org/celo-threshold-bls-rs).

Each ODIS node holds a share of the key which can be used to calculate a piece of the OPRF evaluation that will be sent to the user.
When enough of these pieces are combined, their combination can be used to derive the unique OPRF evaluation (i.e. hash).
The number of key holders ($$m$$) and threshold of signatures required ($$k$$) to construct a full evaluation are both configurable at the time of the DKG ceremony.

### Production setup

As of October 2021, ODIS operates with 7 signers and a threshold of 5 (i.e. $$m=7, k=5$$).
As a result, 5 of the 7 parties must cooperate in order to produce an output from the (P)OPRF function, and as long as at least 3 are honest and secure, no unauthorized requests will be served.

<!-- TODO(victor): Once the new set is in production, information about the 7 operators should be included here -->

### Security properties

The goal the distributed key generation is to make it harder for a hacker, or a corrupt ODIS operator, to compromise the security of ODIS.
In particular, if an attacker has control over any less then the threshold $$k$$ of keys, they cannot make an unauthorized computation (e.g. querying the pepper for a phone number without quota) of the OPRF function.
Additionally, as long as $$k$$ operators remain honest and have access to their keys, honest users will continue to be able to use the service even if $$m-k$$ corrupt operators are refusing their requests.

For example, consider the phone number privacy protocol when there are 7 ODIS operators and the required threshold is 5. An attacker may compute the pepper for all phone numbers if 5 operators are compromised or corrupt. If 3 are corrupt or taken offline (e.g. by DDoS attack) then an attacker may prevent the rest of the operators from generating the pepper for users.

In the case that a single key is compromised, user data will remain private and the service operational; however, it's important that we can detect and perform a key rotation before the number of keys compromised exceeds $$k$$ or $$m - k + 1$$ (whichever is lower). 

## Rotating keys

If a key held by one of the operators is leaked, or if the operator becomes corrupt, a key rotation can allow the group to generate a new set of keys. Once the new keys are in place, operators can destroy their old keys, preventing any use from the compromised key.
Key rotation can also allow new ODIS operators to be added, by creating new keys for all the existing operators as well as the newly added operator.

To rotate keys, a new DKG ceremony must be performed with at least $$k$$ of the $$m$$ original keys.
These newly generated keys will not be compatible with the old keys; however if $$k$$ of the old keys are used, an attacker may still reach the necessary threshold.
Therefore, it's extremely important that all of the old keys are destroyed after a successful key rotation.
This DKG ceremony also provides the opportunity to change the values for $$k$$ and $$m$$, adding or removing operators, or changing the threshold required to compute the OPRF.
Note that this process for key rotation does not change the public key the client uses to [verify](#verification) the results.

## Blinding

When a client queries ODIS to get an OPRF evaluation, the client first blinds the phone number locally using a secret one-time key.
This blinding process preserves the privacy of underlying message (e.g. a mobile number or password) such that ODIS nodes won't learn any of the user's sensitive information.
In addition to protecting the user's privacy, it reduces the risk of targeted censorship.
ODIS operators compute the OPRF against this hidden input value, and return a result which is also hidden from the operators.
After the application receives the response, it unblinds it to receive the final evaluation result.
Note that this blinding process provides privacy to the user _even_ if all of the ODIS operators where corrupted.
This blinding process is what makes the oblivious pseudo random function (OPRF) "oblivious".

## Verification

Query results from ODIS can be verified against the services public key, which is shared with users along with the client library.
By verifying the results, the client can be sure that the service computed the OPRF correctly and that no one could have intercepted and changed the result.

## Combiner

To facilitate the communication needed for the $$k$$ of $$m$$ OPRF evaluation, ODIS includes a combiner service which performs this orchestration for the convenience of wallets and other clients building on Celo.
Like the ODIS operators, the combiner only receives the blinded message and therefore it cannot learn anything about the user's sensitive information.
The combiner also verifies the response from each operator to ensure a corrupt operator cannot affect the resulting pepper.
Clients can additionally verify the response they get from the combiner to ensure the combiner could not have tampered with it.

Anyone can run a combiner, for their own use or for the public.
Currently, cLabs operates one such combiner that may be used by any project building on Celo.

## Rate limiting

As part of its core function, ODIS enforces rate limits on user queries.
Rate limits depend on the application context in which ODIS is being used (e.g. the rate limit is much higher for deriving peppers for phone numbers than for hardening a 6-digit PIN)

### Phone number privacy

The original API, targeted for phone number privacy, enforces a rate limit based on the actions, balance, and verification status or the user on the Celo blockchain.
In order to measure the quota for a given requester, ODIS must check their on-chain account information.
To prove ownership over their account, the POST request contains an Authorization header with the signed message body.
When ODIS nodes receive the request, it authenticates the user by recovering the message signer from the header and comparing it to the value in the message body.

### Domains

In the newer domain separated API, the rate limit can depend on a variety of factors configured to each domain type.
More information about the domains API and the implemented domain types can be found in the respective pages.

<PageRef url="/celo-codebase/protocol/odis/domains" pageName="Domains" />
<PageRef url="/celo-codebase/protocol/odis/domains/sequential-delay-domain" pageName="Sequential Delay Domain" />

A full specification of the Domains API can be found in CIP-40.

<PageRef url="https://github.com/celo-org/celo-proposals/blob/master/CIPs/cip-0040.md" pageName="CIP-40" />

## Request flow diagram

![request flow diagram](https://storage.googleapis.com/celo-website/docs/ODIS-flow-diagram.svg)

## Architecture

![architecture diagram](https://storage.googleapis.com/celo-website/docs/ODIS-architecture-diagram.svg)

The hosted architecture is divided into two components, the combiner and the signers.
Currently the combiner is a cloud function and the signers are independent NodeJS servers run by the operators.
Both services leverage the [Celo Threshold BLS library](https://github.com/celo-org/celo-threshold-bls-rs) which has been compiled to [a Web Assembly module](https://github.com/celo-org/blind-threshold-bls-wasm).

The combiner and signers maintain some minimal state in a SQL database, mainly related to quota tracking.

For storage of the BLS signing key, the signers currently support three cloud-based keystores: Azure Key Vault, AWS Secret Manager, and Google Secret Manager.

# Phone Number Privacy

👇 _Exact replica from [Phone Number Privacy docs](https://docs.celo.org/celo-codebase/protocol/odis/use-cases/phone-number-privacy) to have have all sources in a single place (for editing purposes)_

Celo's [identity protocol](/celo-codebase/protocol/identity) allows users to associate their phone number with one or more addresses on the Celo blockchain.
This allows users to find each other on the Celo network using phone number instead of cumbersome hexadecimal addresses.
The Oblivious Decentralized Identifier Service (ODIS) was created to help preserve the privacy of phone numbers and addresses.

<PageRef url="/celo-codebase/protocol/odis" pageName="ODIS" />

## Understanding the problem

When a user sends a payment to someone in their phone's address book, the mobile client must look up the identifier for that phone number on-chain to find the corresponding Celo blockchain address.
This address is needed in order to create a payment transaction, and the user may only know the phone number of the person they want to pay.
If cleartext phone numbers were used as identifiers directly on the Celo network, then anyone would be able to associate all phone numbers with blockchain accounts and balances (e.g. After searching for addresses with a high balance, they could look up the associated phone number to [phish](https://wikipedia.org/wiki/Phishing) the account owner).
If instead, the identifier was the hash of the recipient's phone number, attackers would still be able to associate phone numbers with accounts and balances via a [rainbow table attack](https://wikipedia.org/wiki/Rainbow_table).

## The solution

The basis of the solution is to derive a user's identifier from both their phone number and a secret pepper that is provided by the Oblivious Decentralized Identifier Service (ODIS).
In order to associate a phone number with a Celo blockchain address, the mobile wallet first queries ODIS for the pepper.
It then uses the pepper to compute the unique identifier that's used on-chain.

Peppers produced by ODIS are cryptographically strong, and so cannot be guessed in a brute force or rainbow table attack.
ODIS imposes a rate limit controlling how many peppers any individual can request, and so prevents an attacker from scanning a large number of phone numbers in an attempt to compromise user privacy.

### Pepper request rate limiting

ODIS imposes a rate limit on requests for peppers in order to limit the feasibility of rainbow table attacks.
When ODIS receives a request for a pepper, it authenticates the request and ensures the requester has not exceeded their quota.
Since blockchain accounts and phone numbers are not naturally Sybil-resistant (i.e. individuals can have many accounts or phone numbers), ODIS bases request quota on the following factors:

- Requester transaction history
- Requester phone number attestation count and success rate
- Requester account balance

The requirements for these factors are configured to make it prohibitively expensive to scrape large quantities of phone numbers while still allowing typical user flows to remain unaffected.
In particular, it should be possible for a user to look up their contacts in order to send them payments.

# Key Hardening

👇 _Exact replica from [Key Hardening docs](https://docs.celo.org/celo-codebase/protocol/odis/use-cases/key-hardening) to have have all sources in a single place (for editing purposes)_

Passwords are useful primitive in a number of applications, allowing a user to authenticate themselves by knowing the secret information.
Unfortunately, effective offline password cracking techniques limit the use of passwords to derive encryption or authentication keys.
An attacker with access to a signature or encrypted file that used a password, or the hash of a password, as the key can make repeated guesses until they find the password.
Given advanced tools such as [`hashcat`](https://hashcat.net/hashcat/) and extensive experience, hackers are very good at guessing passwords.

Rate-limited or expensive hashing can be used to make it much more difficult to crack a password.
Computationally expensive password hashing functions, such as PBKDF and scrypt, are commonly used for this purpose, but provide [limited protection](https://arxiv.org/abs/2006.05023) and are expensive to run on end-user devices.
ODIS implements hashing (i.e. PRF evaluation) with a rate limit controlled by the committee of ODIS operators, and can be used to harden a password into a stronger cryptographic key.
As long as this committee remains collectively honest and secure, an attacker cannot make more guesses at a users password than ODIS allows, making it extremely unlikely a good password will be broken.

Using ODIS for key hardening allows passwords to be used in a number of applications, including to create [encrypted account backups](/celo-codebase/protocol/identity/encrypted-cloud-backup) and as a factor in [smart contract account recovery](/celo-codebase/protocol/identity/smart-contract-accounts).

## Rate limiting

Choosing an appropriately restrictive rate limit is crucial.
Using a rate limit that is too restrictive may cause users to become frustrated as their access is denied if they take too many tries to recall their password, and a rate limit that is too loose can allow an attacker a much better chance at guessing the users password.
The appropriate rate limit is related to how much entropy the user secret has.
* A strong user password can tolerate a loose rate limit, allowing millions of attempts without significant chance of attacker success.
* An average user password can tolerate a moderate rate limit, allowing hundreds of attempts.
* A 4 or 6 digit PIN can tolerate tens of attempts before the attacker has a significant chance of success.

Because the right rate limit is context specific, [Domains](../domains) can be configured to the needs of the user.
The [Sequential Delay Domain](../domains/sequential-delay-domain) is designed for the use case of PIN and password hashing, and can be used to allow for a fixed number of attempts over a configurable time period (e.g. 15 attempts over 3 days).
The Sequential Delay Domain additionally supports signature-based authentication to prevent quota from being consumed by any except the intended user.

## Salting

Even with the use of ODIS to prevent brute-force guessing of a password, it remains important to include a user-specific value in the hashing request as a salt to prevent [rainbow table attacks](https://wikipedia.org/wiki/Rainbow_table).
A salt can be included in the Domain parameter of the request to ODIS to ensure a rate limit is enforced specific to the user's context.
Using a random salt value is recommended, however a client identifier such as a username or [phone number hash](/celo-codebase/protocol/odis/use-cases/phone-number-privacy) can also be used.

## Password filtering

In addition to using ODIS to harden passwords chosen by users, it is recommended that the application help the user choose a good password during onboarding.
Password filtering, blocking the user from setting a password which may be weak, can greatly improve the quality of a user's password and prevent it being broken by guessing the most common passwords (e.g. "password").
[NIST 800-63](https://pages.nist.gov/800-63-3/sp800-63-3.html) recommends that passwords should be checked against a list of known compromised passwords, such as [HIBP Passwords](https://haveibeenpwned.com/Passwords).
Additional research has found other [practical techniques for increasing the strength of passwords chosen by users](https://www.andrew.cmu.edu/user/nicolasc/publications/Tan-CCS20.pdf).

# ODIS Domains

👇 _Exact replica from [ODIS Domains docs](https://docs.celo.org/celo-codebase/protocol/odis/domains) to have have all sources in a single place (for editing purposes)_

::: caution
Domain API features described here are not deployed to Mainnet ODIS as of April 1, 2022.
:::

In order to support use cases such as password hardening, and future applications, ODIS implements Domains.
A Domain instance is structured message sent to ODIS along with the secret blinded message.
Unlike the blinded message, the Domain instance is visible to the ODIS service and allows the client to specify context information about their request.
This context information is used to decide what rate limit and/or authentication should be applied to the request, and is combined into the result to ensure output is unique to the context.
The Domain instance and blinded message are both passed to the ODIS partially oblivious pseudorandom function (POPRF), which is a new construction extending upon the [OPRF function](/celo-codebase/protocol/odis) used in the [phone number privacy service](/celo-codebase/protocol/odis/use-cases/phone-number-privacy).

As an example, a Domain for hashing an account password might specify an application username of "vitalik.eth" (context) and a cap of 10 password attempts (rate-limiting parameter).
These would be combined with the user's password (blinded input) in the POPRF, which acts as a one-way function, to form the final output.
As a result the rate limiting parameters, in this case allowing a total of 10 queries, can be set to arbitrary values but are effectively binding once chosen.
This allows the parameters to be tuned to the needs of the individual user or application and prevents potential overlap of different use cases.

Queries with distinct domain specifiers will receive uncorrelated output.
For example, output from ODIS with the phone number domain and message `18002738255` will be distinct from and unrelated to the output when requesting with a password domain and message `18002738255`.

In order to make this scheme flexible, allowing for user-defined tuning of rate-limits and the introduction of new rate limiting and authorization rules in the future, domains are defined as serializeable structs.
New domain types, with associated rate-limiting rules, may be added in the future to meet the needs of new applications.

## Specification

A full specification of Domains and the related ODIS APIs is available in CIP-40.

<PageRef url="https://github.com/celo-org/celo-proposals/blob/master/CIPs/cip-0040.md" pageName="CIP-40" />

## Implemented Domains

<PageRef url="/celo-codebase/protocol/odis/domains/sequential-delay-domain" pageName="Sequential Delay Domain" />

## Creating a Domain Type

The Domains interface is designed to be flexible to facilitate new applications for the ODIS POPRF function.
If you have an application that would benefit from a new Domain type and rate limiting ruleset, the first step is to open an extension to the CIP-40 standard.

New Domain types are standardized through a lighter version of the [general CIP process](https://github.com/celo-org/celo-proposals/blob/master/CIPs/cip-0000.md).
Open a PR against the celo-org/celo-proposals repository to add a specification for your new domain to the [CIP-40 extensions folder](https://github.com/celo-org/celo-proposals/tree/master/CIPs/CIP-0040).
As an example for what you should include, take a look at the [specification](https://github.com/celo-org/celo-proposals/blob/master/CIPs/CIP-0040/sequentialDelayDomain.md) for the `SequentialDelayDomain`.
When it is ready for review, contact a [CIP editor](https://github.com/celo-org/celo-proposals/blob/master/CIPs/cip-0000.md#cip-editors) to help get reviews from the ODIS core development team.

Implementing a new Domain type, which includes new rate limiting to be enforced by the ODIS operators, requires an upgrade to the ODIS server implementation.
Once the new domain type is standardized, this implementation can be written and deployed to the staging and production ODIS service operators.

# Sequential Delay Domain

👇 _Exact replica from [Sequential Delay Domain docs](https://docs.celo.org/celo-codebase/protocol/odis/domains/sequential-delay-domain) to have have all sources in a single place (for editing purposes)_

The Sequential Delay Domains is an [ODIS Domain](/celo-codebase/protocol/odis/domains) supporting signature-authenticated rate limits defined as a series of time-delayed stages.
The motivating use case is allowing wallets to define how often users can attempt to recover their account via the scheme outlined in [Pin/Password Encrypted Account Recovery](/celo-codebase/protocol/identity/encrypted-cloud-backup), but can be used in any other application that need an authenticated rate limit represented as a series of time delayed stages.

## Specification

A full specification of the Sequential Delay Domain is available in an extension to CIP-40.

<PageRef url="https://github.com/celo-org/celo-proposals/blob/master/CIPs/CIP-0040/sequentialDelayDomain.md" pageName="Sequential Delay Domain Specification" />
