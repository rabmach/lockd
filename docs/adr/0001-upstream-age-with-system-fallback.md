# Prefer user-level upstream age with system fallback

lockd is bound to **upstream age**, installing a **managed age** copy at user level rather than depending on the distribution package (Debian trixie ships 1.2.1 while upstream 1.4.0 made post-quantum keys the default). lockd uses the **effective age**: the higher version of **managed age** and **system age**, with managed winning ties; a broken managed copy falls back to system age. Installing or updating managed age is always explicit, user-level (never sudo), verified by checksum, and rollback-able; Debian's `/usr/bin/age` is never touched.

## Considered Options

- **Distribution package only**: rejected — stale releases miss security defaults and features such as post-quantum keys and `age-inspect`.
- **Bundle age binaries in the lockd repo**: rejected — repository bloat, licensing/version drift, and update latency.
- **Managed age strictly, ignoring a newer system age**: rejected — security first; never run older crypto just because it is the managed copy.

## Consequences

Because fallback can land on an older system age, lockd guards version-dependent crypto instead of invoking it blindly: operations needing newer support fail with an actionable message rather than old age's raw error or a silent legacy key — using a **post-quantum key** or decrypting a post-quantum file requires age ≥ 1.3, and generating a new key requires age ≥ 1.4. Passphrase flows still work on the older fallback. Rollback to a previous **managed age** is allowed for a broken release, but never automatically to one too old to read files created with the newer version.
