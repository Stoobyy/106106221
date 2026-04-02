Here is the complete study material for Lectures 31–40:

---

# Foundations of Cryptography — Lectures 31–40: Exam Study Guide

---

## Lecture 31: Random Oracle Model — Part I

### Summary
- The **Random Oracle Model (ROM)** is an idealized proof framework used when security cannot be proved using only standard hash function properties (i.e., collision-resistance).
- In ROM, the hash function is modeled as a **truly random function** accessible to all parties only via oracle queries.
- No entity (honest or adversary) knows the internal code of the oracle; all evaluations go through a private oracle call.
- The oracle is maintained as a **lazy-evaluation table**: on a new input `x`, a fresh uniformly random `y` is chosen and stored; repeated queries for `x` return the same `y`.
- **Three key ROM properties**: (1) Pseudorandomness of unqueried outputs; (2) Extractability; (3) Programmability.
- ROM is a "middle ground" between having no security proof and a rigorous standard-model proof.
- In a ROM proof, probability is taken over **both** party randomness and the random choice of oracle H.
- Security in ROM is not guaranteed for every concrete instantiation of H — it may fail for specific hash functions.
- **Demonstration**: H(x) alone (single-input hash) constitutes a PRG in ROM, provably secure.
- The key insight in the PRG proof: if the distinguisher never queries H on the challenger's chosen `x`, the output looks uniformly random — and the probability that it does query that exact x is at most |Q|/2^(l_in), which is negligible.

### Key Definitions & Results

- **Random Oracle Model (ROM)**: A model where the hash function H is replaced by a truly random function; every entity has only oracle (black-box) access. Each fresh invocation of the scheme sees an independently chosen random H.

- **Lazy Evaluation**: The oracle maintains a table of (x, y) pairs. If x is queried for the first time, a uniformly random y is sampled from the output domain and stored. Subsequent queries for x return the same y. This ensures the oracle behaves exactly as a truly random function.

- **Pseudorandomness Property (ROM)**: If x has not been queried, H(x) is uniformly random from {0,1}^l — even if x is fully known and not uniformly random. (Contrast: PRG pseudorandomness only applies when the seed is secret and uniformly random.)

- **Extractability Property**: In a reduction proof, the constructed adversary A' invokes the original adversary A as a subroutine and thereby learns all oracle query inputs x that A would make. A' can "extract" these queries because A is run internally.

- **Programmability Property**: In a reduction, A' (simulating the oracle for A) can freely choose and set the output y = H(x) for any queried input x. A' picks y uniformly at random and returns it — A cannot distinguish this simulated oracle from a real one.

- **Standard Model vs. ROM**: In the standard model, H is a fixed publicly known function; probability is taken only over party randomness. In ROM, H is freshly randomized per invocation; probability is also over the random choice of H.

- **PRG in ROM** (Construction): Define G: {0,1}^(l_in) → {0,1}^(l_out) by G(x) = H(x). This is a secure PRG in ROM. Security proof: Pr[distinguisher queries H on the challenger's x] ≤ |Q|/2^(l_in) = negl(n). Conditioned on this not happening, the output is uniformly random regardless of b.

### Q&A

**Q:** What is the ROM, and why is it introduced?
**A:** The ROM replaces the hash function with a truly random function accessible only via oracle calls. It is introduced because many practical cryptographic constructions based on hash functions cannot have their security proved using only collision-resistance. ROM provides a middle ground, completing the security proof under the idealized assumption that H is a true random function.

**Q:** What is the extractability property and why doesn't it violate the privacy of oracle calls?
**A:** Extractability says that in a reduction, the adversary A' can see all oracle query inputs that the original adversary A submits — because A is run as a subroutine "inside" A's mind, not as an external party. This does not violate privacy because A' is not an external eavesdropper on A's channel; it is the entity orchestrating A's execution.

**Q:** Show that G(x) = H(x) is a PRG in ROM where the input length is l_in bits.
**A:** In the PRG indistinguishability game, the challenger picks x uniformly at random and either returns H(x) (b=1) or a fresh random y (b=0). The distinguisher D makes at most |Q| polynomial queries. The probability that D queries H exactly at the challenger's x is ≤ |Q| / 2^(l_in) = negl(n). Conditioned on x not being queried, H(x) is an unqueried output, hence uniformly random by the ROM pseudorandomness property — identical to the b=0 case. So D cannot distinguish the two cases, proving G is a PRG in ROM.

**Q:** Why is ROM security weaker than standard-model security?
**A:** In ROM, security holds only on average over random choices of H, not for every fixed H. When H is instantiated by a concrete deterministic function (e.g., SHA-256), all parties including the adversary can see H's full code — the oracle-access assumption breaks down. Thus a ROM-secure scheme may fail with specific hash function instantiations.

**Q:** How does the ROM proof probability differ from a standard-model proof probability?
**A:** In a standard-model proof, probability is taken over the random choices of the parties only (the key, encryption randomness, etc.), since H is a fixed known function. In a ROM proof, probability is taken over both the random choices of the parties **and** the random instantiation of H at the start of each protocol run.

---

## Lecture 32: Random Oracle Model — Part II

### Summary
- Two schools of thought on ROM: opponents argue concrete hash functions cannot behave as true random oracles; proponents argue ROM proves soundness of design and ROM-secure schemes have no known real-world breaks.
- Recommended stance: prefer standard-model proofs; if unavailable, a ROM proof is better than no proof, especially for highly efficient constructions.
- **Commitment scheme**: A two-party primitive with a commit phase (hiding) and an open phase (binding).
- Hash-based commitment: `Com(m; s) = H(m || s)` where s is uniform n-bit randomness.
- **Binding** is proved from collision-resistance alone (standard model).
- **Hiding** can only be proved in ROM — the proof relies on the fact that the adversary cannot have queried H on any input of the form `(m_b || s)` without knowing s.
- **Key Derivation Function (KDF)**: Derives a uniform key from high-entropy (but possibly non-uniform) pre-shared data m using `k = H(m)`.
- KDF security in ROM: if the data distribution has L bits of min-entropy, the probability of the adversary querying H at the exact value m is at most q/2^L, which is negligible for large L.
- Both commitment hiding and KDF security provably require ROM; collision-resistance alone is insufficient.

### Key Definitions & Results

- **Commitment Scheme**: A two-phase protocol (commit, open) between sender S and receiver R. Algorithms: `Com(m; s) → c` and `Open(c, m, s) → {0,1}`.

- **Hiding Property**: Informally, a corrupt receiver cannot determine the committed message by observing c. Formally modeled by the **hiding experiment** Comm-Hide(A): adversary submits (m_0, m_1); challenger commits m_b for random b; adversary outputs b'. Scheme is hiding if Pr[b' = b] ≤ 1/2 + negl(n).

- **Binding Property**: A corrupt sender cannot open a commitment c in two different ways. Formally, adversary wins **Comm-Bind(A)** if it outputs a commitment c and two message-randomness pairs (m, s) and (m*, s*) such that `Com(m;s) = Com(m*;s*) = c` with m ≠ m*. Scheme is binding if Pr[win] ≤ negl(n).

- **Hash-Based Commitment**: `Com(m; s) = H(m || s)`. To open: reveal (m, s). Receiver checks H(m||s) = c.
  - **Binding proof (standard model)**: If A_bind produces a collision for Com, then A_coll = (m||s, m*||s*) is a collision for H. Since H is collision-resistant, Pr[A_bind wins] ≤ Pr[A_coll wins] = negl(n).
  - **Hiding proof (ROM)**: The randomness s is secret. Pr[adversary queries H on any input of the form (·||s)] ≤ |Q|/2^n = negl(n). Conditioned on no such query, c = H(m_b || s) is uniformly random from the adversary's view — it reveals nothing about b.

- **Min-Entropy**: A distribution X has **L bits of min-entropy** if for all x: Pr[X = x] ≤ 2^(−L). This means even the most likely outcome has probability at most 2^(−L). An adversary's best single guess of x succeeds with probability at most 2^(−L).

- **Key Derivation Function (KDF)**: Takes pre-shared high-entropy data m and outputs a uniform-looking key k = H(m). Secure in ROM if m has L bits of min-entropy: Pr[adversary queries H at m in q queries] ≤ q/2^L = negl(n) for large L.

- **ASCII attack example**: Converting uppercase password characters to ASCII is insecure because all uppercase ASCII codes start with `010`, making 37.5% of bits fixed and publicly known — showing why ad-hoc KDFs are insecure.

### Q&A

**Q:** What are the two security properties of a commitment scheme and which requires ROM?
**A:** Binding (a corrupt sender cannot open c two ways) and Hiding (a corrupt receiver cannot determine the committed message). Binding follows from collision-resistance alone (standard model). Hiding can only be proved in ROM because the proof requires arguing that the adversary cannot have queried H at the secret input `m_b || s` without knowing s.

**Q:** Prove the binding property of `Com(m; s) = H(m || s)` assuming H is collision-resistant.
**A:** Suppose A_bind wins: it outputs (c, (m,s), (m*,s*)) with m ≠ m* and H(m||s) = H(m*||s*) = c. Construct A_coll that runs A_bind and outputs (m||s, m*||s*). This is a valid collision for H (distinct inputs since m ≠ m*). So Pr[A_bind wins] ≤ Pr[A_coll finds collision] = negl(n) by collision-resistance.

**Q:** What is min-entropy and how is it used in KDF security?
**A:** A distribution X has L bits of min-entropy if Pr[X = x] ≤ 2^(−L) for all x. For the KDF k = H(m), even if the adversary makes q oracle queries, its best strategy is to guess m as the most likely value. The probability of any single query hitting m is at most 2^(−L), so Pr[any of q queries hits m] ≤ q/2^L = negl(n) if L is sufficiently large. Hence k = H(m) is uniformly random from the adversary's view.

**Q:** Why can't the hiding property of the hash-based commitment be proved in the standard model?
**A:** In the standard model, H is a fixed publicly known function. Given a commitment c = H(m || s), the adversary can evaluate H on m_0 || s and m_1 || s for any s it guesses, or use algebraic properties of H to extract information. There is no standard-model property of H (not even collision-resistance or one-wayness) that prevents the adversary from distinguishing H(m_0 || s) from H(m_1 || s). ROM is essential because it ensures H(m_b || s) looks uniformly random if s has never been queried.

**Q:** Compare the two schools of thought on ROM.
**A:** Against ROM: (1) No concrete hash function behaves as a true random oracle; (2) Adversaries in practice know the full code of H; (3) ROM security is not preserved under concrete instantiation. For ROM: (1) A ROM proof confirms the design is sound — any break must come from weakness in H itself; (2) Most ROM-secure schemes have no known real-world breaks; (3) A ROM proof is far better than no proof at all; (4) ROM-secure schemes are often far more efficient than standard-model alternatives.

---

## Lecture 33: Authenticated Encryption

### Summary
- **Three goals of secure communication**: Privacy, Authenticity, Integrity. SKE achieves only privacy; MAC achieves only authenticity/integrity.
- **Authenticated Encryption (AE)** combines both into a single primitive achieving all three goals simultaneously.
- Syntax of AE: algorithms (Gen, Enc, Dec) where Dec can output either a plaintext m or a special symbol ⊥ (invalid ciphertext).
- An encryption scheme is AE if it satisfies both **CCA-security** AND **Ciphertext Integrity (CI)**.
- AE is strictly stronger than CCA-security: AE ⟹ CCA, but CCA ⟹ AE (there exist CCA-secure schemes without CI).
- CI prevents an adversary from forging a new ciphertext that decrypts to a valid plaintext not previously encrypted.
- Counterexample: Encrypting m with `Enc(k, m) = F_k(m || r)` (a strong PRP on n bits, input is n/2-bit m concatenated with random r) is CCA-secure but lacks CI — any n-bit string is a valid ciphertext.

### Key Definitions & Results

- **Authenticated Encryption (AE) Scheme**: A symmetric encryption scheme Π = (Gen, Enc, Dec) where Dec outputs either m ∈ M or ⊥, and the scheme satisfies:
  1. **CCA-security** (semantic security under chosen-ciphertext attack)
  2. **Ciphertext Integrity (CI)**

- **CCA-Security**: The adversary has access to an encryption oracle and a decryption oracle both before and after receiving the challenge ciphertext c*. It cannot submit c* itself to the decryption oracle post-challenge. Formally: Pr[CCA-Exp_A,Π(n) = 1] ≤ 1/2 + negl(n).

- **Ciphertext Integrity (CI)**: Modeled by experiment Enc-Forge_A,Π:
  - Training phase: adversary adaptively queries encryption oracle to get ciphertexts c_1,...,c_q for messages m_1,...,m_q.
  - Adversary outputs a forged ciphertext c.
  - Adversary wins if: (i) Dec(k, c) ≠ ⊥ AND (ii) Dec(k, c) ∉ {m_1,...,m_q}.
  - CI holds if Pr[win] ≤ negl(n).
  - Note: the restriction Dec(k,c) ∉ {m_i} is necessary to exclude replay attacks.

- **AE implies CCA-security** (trivially, by definition).

- **CCA-security does NOT imply AE**: Example — Enc(k, m) = F_k(m || r) where F is a strong PRP, m ∈ {0,1}^(n/2), r ∈_R {0,1}^(n/2). CCA-secure (argued by PRP security), but CI fails because any arbitrary n-bit string c' is a valid ciphertext (decryption always succeeds, producing some m', violating CI).

- **Consequence of AE**: An AE scheme converts a public insecure channel into a **virtual secure authenticated channel**. Privacy ← CCA-security; Authenticity/Integrity ← CI (if Dec(k,c) ≠ ⊥, then c was sent by the legitimate party holding key k, with overwhelming probability).

### Q&A

**Q:** What two properties must an encryption scheme satisfy to be an Authenticated Encryption scheme?
**A:** CCA-security (semantic security under chosen-ciphertext attacks, including decryption oracle access) and Ciphertext Integrity (no adversary can forge a new ciphertext that decrypts to a valid plaintext not previously produced by the sender). Both are required simultaneously.

**Q:** What is ciphertext integrity and why does the definition exclude replay attacks?
**A:** CI requires that an adversary who sees legitimate ciphertexts c_1,...,c_q for messages m_1,...,m_q cannot produce a new ciphertext c such that Dec(k,c) ∉ {m_1,...,m_q} ∧ Dec(k,c) ≠ ⊥. Replay attacks (submitting an already-seen c_i) are excluded because they do not represent forgery of new content — the receiver might handle replays via sequence numbers or timestamps. CI focuses on preventing injection of new, valid content.

**Q:** Give a construction that is CCA-secure but not AE, and explain why.
**A:** Let F be a strong PRP on n-bit inputs/outputs. For m ∈ {0,1}^(n/2), define Enc(k, m) = F_k(m || r) where r ←_R {0,1}^(n/2). Dec(k, c) = first n/2 bits of F_k^(−1)(c). This is CCA-secure (argued via PRP indistinguishability — the random r hides m). However, it lacks CI: any random n-bit string c' is a valid ciphertext that decrypts to some m' — an adversary can trivially win the CI experiment with no encryption oracle queries needed.

**Q:** Why do SKE and MAC alone fail to achieve all three communication goals?
**A:** SKE provides confidentiality/privacy but not integrity or authenticity — an adversary can inject or modify ciphertexts undetected, since there is no authentication check. MAC provides authenticity and integrity but not privacy — the tag reveals nothing about message content but the message itself is sent in the clear. Neither alone satisfies all three goals; combining them via AE achieves all three simultaneously.

**Q:** What is the interpretation of ⊥ in AE decryption, and when is it output?
**A:** ⊥ (bottom/invalid) is a special symbol output by Dec when the received ciphertext is not a valid encryption of any message under the shared key k. It signals to the receiver that the ciphertext was either forged, corrupted, or replayed. This output is essential: its presence means CI can be meaningfully defined and the receiver can reject illegitimate ciphertexts.

---

## Lecture 34: Composing CPA-Secure Cipher with MAC — Part I (Encrypt-then-Authenticate)

### Summary
- Goal: generically compose any CPA-secure Π_CPA and any strong-CMA-secure MAC Π_MAC to obtain an AE scheme.
- Three composition approaches exist; this lecture covers **Encrypt-then-Authenticate (EtA)**.
- **EtA construction**: Key = (k_e, k_m) independently; Enc: first encrypt m with k_e to get c, then compute MAC tag t = Tag(k_m, c) on the ciphertext; output (c, t). Dec: first verify tag t on c; if valid, decrypt c with k_e; if invalid, output ⊥.
- **Theorem**: EtA of any CPA-secure scheme + any strong-CMA-secure MAC always yields an AE scheme.
- **Proof intuition**: MAC security makes the decryption oracle useless to any CCA attacker (it cannot forge a new valid ciphertext), reducing CCA to CPA. The CPA component then provides semantic security.
- Key proof event: **"valid query"** = CCA attacker submits a new ciphertext (c|t) that decrypts without ⊥. The MAC's strong-CMA security ensures Pr[valid query] = negl(n).
- The composed scheme is CCA-secure because when valid query doesn't occur, all decryption oracle responses are ⊥ — making the decryption oracle useless — reducing any CCA attacker to a CPA attacker.

### Key Definitions & Results

- **Encrypt-then-Authenticate (EtA)**:
  - Gen: k_e ← Gen_CPA; k_m ← Gen_MAC; output (k_e, k_m).
  - Enc((k_e, k_m), m): c ← Enc_CPA(k_e, m); t ← Tag(k_m, c); output (c, t).
  - Dec((k_e, k_m), (c, t)): if TagVer(k_m, c, t) = 1, output Dec_CPA(k_e, c); else output ⊥.

- **Theorem (EtA correctness)**: If Π_CPA is CPA-secure and Π_MAC is strongly-CMA-secure, then the EtA composition Π is an authenticated encryption scheme.

- **"New ciphertext"**: A ciphertext (c|t) is called "new" if (a) the adversary did not obtain it from the encryption oracle, OR (b) it differs from the challenge ciphertext c*.

- **"Valid query" event**: The CCA adversary submits a new ciphertext (c|t) to the decryption oracle, and Dec returns a non-⊥ output. Claim: Pr[valid query] ≤ negl(n) (follows from strong-CMA security of MAC — any new (c,t) with valid t constitutes a MAC forgery).

- **Proof of CCA-security via reduction**: Pr[CCA attacker wins] = Pr[wins ∧ valid query] + Pr[wins ∧ ¬valid query] ≤ Pr[valid query] + Pr[wins | ¬valid query] ≤ negl(n) + (1/2 + negl(n)). The second term is bounded because conditioned on ¬valid query, the decryption oracle is useless (always returns ⊥), reducing the CCA attacker to a CPA attacker — and the underlying scheme is CPA-secure.

- **Strong-CMA security**: The MAC is strongly-CMA-secure if no poly-time adversary, given access to a tag generation oracle, can produce a new valid (message, tag) pair, where "new" means the message has not been queried OR the tag is different from what the oracle returned. (This is stronger than standard CMA, which only requires that the message is new.)

### Q&A

**Q:** Describe the Encrypt-then-Authenticate construction and its decryption procedure.
**A:** EtA uses a composite key (k_e, k_m). To encrypt m: compute c = Enc_CPA(k_e, m), then t = Tag(k_m, c), and output (c, t). To decrypt (c, t): first verify TagVer(k_m, c, t) = 1; if yes, output Dec_CPA(k_e, c); if no, output ⊥. The tag is computed over the ciphertext, not the plaintext.

**Q:** Why does the "valid query" event having negligible probability imply CI of the EtA scheme?
**A:** CI requires that no adversary can forge a ciphertext (c, t) that decrypts to a valid m not in the set of previously encrypted messages. A "valid query" to the decryption oracle is exactly such a forgery: (c, t) is new and Dec(k, c, t) ≠ ⊥. If the adversary can win the CI experiment, it creates a valid query event. Since Pr[valid query] = negl(n) by MAC strong-CMA security, CI holds.

**Q:** Why is strong-CMA (rather than plain CMA) security needed for the MAC in EtA?
**A:** In the CCA reduction, the MAC key k_m is known to the reduction adversary A_CPA (it generates k_m itself). The reduction may answer decryption oracle queries by checking tag validity using k_m. If a CCA adversary submits a previously-seen ciphertext c_i with a different (but valid) tag t', and only plain CMA security held, this might not count as forgery since the message c_i was seen before. Strong-CMA security ensures that even producing a new valid tag for an old message counts as a forgery, closing this loophole.

**Q:** Explain the hybrid proof argument that EtA is CCA-secure.
**A:** Pr[A_CCA wins] ≤ Pr[valid query occurs] + Pr[A_CCA wins | no valid query]. The first term is negl(n) by MAC strong-CMA security. For the second term: if no valid query occurs, every new ciphertext submitted to the decryption oracle returns ⊥, making the decryption oracle completely useless. So A_CCA effectively operates as a CPA attacker. By CPA-security of Π_CPA, Pr[A_CCA wins | no valid query] ≤ 1/2 + negl(n). Combining: Pr[A_CCA wins] ≤ 1/2 + negl(n), proving CCA-security.

**Q:** What distinguishes Encrypt-then-Authenticate from Authenticate-then-Encrypt structurally?
**A:** In EtA, the MAC tag is computed on the **ciphertext** c, not the plaintext. So the order is: encrypt m → get c → tag c → output (c, t). In Authenticate-then-Encrypt (AtE), the tag is computed on the **plaintext** m first, then (m || t) is encrypted together. The key distinction is that in EtA, the tag protects the ciphertext, which prevents malleability; in AtE, the tag does not protect the padding/encryption layer, enabling attacks like the padding oracle attack.

---

## Lecture 35: Composing CPA-Secure Cipher with MAC — Part II (E&A and AtE)

### Summary
- Completes the study of three composition approaches; EtA (Lecture 34) always gives AE. This lecture shows the other two **do not** always give AE.
- **Encrypt-and-Authenticate (E&A)**: Encrypt m to get c; authenticate the plaintext m to get t; output (c, t). If MAC is deterministic, the tag t leaks information about m — breaking CPA-security of the composed scheme.
- **Authenticate-then-Encrypt (AtE)**: Compute t = Tag(k_m, m); encrypt (m || t) to get c; output c. AtE need not always give AE.
- **CBC mode padding vulnerability**: CBC uses PKCS#5 padding — b bytes are appended, each with value b. This requires range b ∈ {1, ..., L}.
- **Padding oracle attack**: An active adversary can learn any message byte by modifying ciphertext blocks and observing whether decryption produces a "bad padding" or "authentication error" response. The timing/ordering of error messages creates an oracle.
- **AtE + CBC = insecure**: The tag protects m but not the padding p. The padding remains unprotected, enabling a padding oracle attack that violates CCA-security of the composed scheme.

### Key Definitions & Results

- **Encrypt-and-Authenticate (E&A)**:
  - Enc((k_e, k_m), m): c ← Enc_CPA(k_e, m); t ← Tag(k_m, m); output (c, t).
  - Dec: decrypt c, verify t on recovered m.
  - **Problem**: If MAC has a deterministic Tag algorithm, then for the same m, the tag t is always identical regardless of how many times m is encrypted. Two encryptions of m produce (c_1, t) and (c_2, t) — same t. An adversary can distinguish encryptions of m_0 vs m_1 by comparing the t parts. Hence E&A **need not be CPA-secure** even when Π_CPA and Π_MAC are individually secure.

- **Authenticate-then-Encrypt (AtE)**:
  - Enc((k_e, k_m), m): t ← Tag(k_m, m); c ← Enc_CPA(k_e, m || t); output c.
  - Dec: c' ← Dec_CPA(k_e, c); parse as (m, t, padding); check padding, then verify t on m.

- **CBC Mode with PKCS#5 Padding**: If the message byte-length is not a multiple of block size L, append b bytes each with value b, where b ∈ {1, ..., L}. If no padding needed conceptually, still add a full dummy block of L bytes each containing L (to make padding unambiguous/invertible). Decryption: read last byte value b, check if all last b bytes equal b; if not, output "bad padding."

- **CBC Malleability**: If an adversary flips a bit in ciphertext block c_1, the corresponding bit in the recovered plaintext block m_2 is also flipped (due to XOR chaining). Formally, if c_1 is replaced by c_1 ⊕ Δ, then the recovered m_2 becomes m_2 ⊕ Δ. This is the basis of the padding oracle attack.

- **Padding Oracle Attack**: The adversary prepares modified ciphertext blocks by XOR-ing Δ_i values into c_1 and observing whether the receiver reports "bad padding" or proceeds. From the error response pattern, the adversary deduces: (1) the number of bytes padded b; (2) any specific message byte B by solving B ⊕ i = b+1 (the equation yielding "no bad padding" response).

- **AtE + CBC Insecurity**: In AtE, the MAC tag t authenticates m but not the padding p. The error responses (bad padding vs. authentication error) leak which check failed first, giving the adversary a timing/type channel equivalent to a padding oracle. This allows the adversary to learn message bytes, violating CCA-security.

- **Conclusion**: Of the three approaches, **only EtA always generically yields an AE scheme**. E&A and AtE are not reliable.

### Q&A

**Q:** Why does Encrypt-and-Authenticate fail when the MAC has a deterministic tag generation algorithm?
**A:** If Tag is deterministic, encrypting the same message m twice yields (c_1, t) and (c_2, t) where t = Tag(k_m, m) is always identical. An adversary submitting the same message twice sees the same tag, allowing it to distinguish plaintext m_0 from m_1 by comparing the t component. This immediately breaks the CPA-indistinguishability of the composed scheme.

**Q:** Describe the padding oracle attack on CBC mode.
**A:** The adversary intercepts a ciphertext (c_0, c_1, c_2) for a two-block padded message. It modifies only the first byte of c_1 to produce c_1' = c_1 ⊕ Δ and submits (c_0, c_1', c_2). At the receiver, the recovered m_2 becomes m_2 ⊕ Δ. If "bad padding" is reported, the adversary learns the current modification creates invalid padding, revealing information about the padding byte value. By exhaustive byte-by-byte modification and observing "bad padding" vs. "no error" responses, the adversary learns the exact padding length b, and from b, can recover each message byte B by solving B ⊕ i = b+1 across different values of i.

**Q:** Why does the Authenticate-then-Encrypt approach fail when CBC mode is used as the CPA scheme?
**A:** The MAC tag t is computed on plaintext m and appended, then (m || t) is encrypted with CBC. However, the CBC decryption also appends PKCS padding p which is not authenticated. The receiver checks padding first, then MAC. An adversary can forge CBC ciphertexts with modified padding, observe "bad padding" (fast) vs. "authentication error" (slow) responses, gain access to a padding oracle, and recover message bytes — violating CCA-security. The root cause: the MAC protects m but not p, and the two different error messages create an exploitable channel.

**Q:** What is the PKCS#5 padding scheme? Why is b ∈ {1, ..., L} and not {0, ..., L-1}?
**A:** In PKCS#5, to make a message's byte length a multiple of L, append b bytes each containing the integer b. If the length is already a multiple of L, b = L is used (a full dummy block of L bytes, each = L) rather than b = 0. This is because b = 0 would mean "no padding," making it ambiguous whether the last byte of the original message or a padding byte is being read. Setting b = L when no padding is needed ensures the encoding is always invertible (unambiguous).

**Q:** Rank the three composition approaches (EtA, E&A, AtE) by security guarantee.
**A:** EtA is the only approach that **always** generically yields an AE scheme regardless of the underlying CPA and MAC instantiations. Both E&A and AtE are **not guaranteed** to yield AE in general. E&A fails if the MAC is deterministic (breaks CPA-indistinguishability). AtE fails when the CPA scheme is CBC (padding oracle breaks CCA-security). Hence the recommendation is to always use EtA.

---

## Lecture 36: Key Exchange Protocols — Part I

### Summary
- **Key exchange problem**: How can sender S and receiver R, sharing no pre-existing secret, agree on a common random key over a public insecure channel?
- This is a classic catch-22: to securely communicate a key, you need a key; to get a key, you need to communicate.
- **Anonymous key exchange**: Both parties know each other's identity but share nothing. The goal is a pair of interactive protocols (Π_S, Π_R) whose common output is a key unknown to any eavesdropper.
- **Two security notions**: Weak-privacy (adversary cannot learn key in entirety) and Strong-privacy (adversary cannot distinguish key from random — indistinguishability-based).
- Both are modeled by eavesdropper-based experiments (passive adversary only sees the transcript T).
- Key insight behind Diffie-Hellman: asymmetric tasks — easy to do, extremely hard to undo. Analogy: mixing colors (easy), separating mixture (hard).
- Abstract DH protocol requires functions E and F with properties enabling each party to compute F(α, β) from their own secret plus the other's contribution E(β) or E(α), while an eavesdropper seeing only E(α), E(β) cannot compute F(α, β).

### Key Definitions & Results

- **Anonymous Key Exchange Protocol**: A pair (Π_S, Π_R) of interactive randomized protocols. At the end, S outputs k_S and R outputs k_R. Correctness: Pr[k_S = k_R] ≥ 1 − negl(n) (often assumed = 1 for simplicity in definitions). Protocol transcript T_Π is a random variable depending on both parties' coins.

- **Weak-Privacy (KE^weav)**: Adversary A sees transcript T_Π and must output k'. A wins if k' = k (the exact shared key). Scheme has weak-privacy if Pr[A wins KE^weav] ≤ negl(n). Goal: adversary cannot recover k entirely. Not an indistinguishability definition.

- **Strong-Privacy (KE^eav)**: Challenger simulates protocol, generates T_Π and k. With prob 1/2, gives adversary (T_Π, k); with prob 1/2, gives (T_Π, k') for random k' ←_R K. Adversary must distinguish which case. Strong-privacy holds if Pr[A wins] ≤ 1/2 + negl(n). Equivalently: the distinguishing advantage is negl(n).

- **Weak vs. Strong privacy**: Strong-privacy implies weak-privacy (if the key is computationally indistinguishable from random, it cannot be computed entirely). Strong-privacy requires a stronger assumption. Some mild hardness assumptions (one-way functions) suffice for weak-privacy; DDH-type assumptions are needed for strong-privacy.

- **Abstract DH Requirements on E and F**: E: X → Y (easy to compute). F: X × X → Y. Required: (i) E is easy to compute; (ii) given α and E(β), easy to compute F(α, β); given E(α) and β, easy to compute F(α, β); (iii) for weak-privacy: hard to compute F(α, β) given only E(α), E(β); (iv) for strong-privacy: F(α, β) is computationally indistinguishable from a random Y-element, given E(α), E(β).

- **Abstract DH key exchange protocol**:
  - Public setup: descriptions of E and F.
  - S picks α ←_R X, computes E(α), sends to R.
  - R picks β ←_R X, computes E(β), sends to S.
  - S computes k_S = F(α, β) using α and E(β).
  - R computes k_R = F(α, β) using β and E(α).
  - Both agree on the common F(α, β).

### Q&A

**Q:** What is the key exchange problem and why is it described as a "catch-22"?
**A:** The key exchange problem asks: how can S and R, with no pre-shared secret, agree on a private key over a public insecure channel? It is a catch-22 because: to establish a private key securely, you typically need an existing shared secret; but to get such a secret, you need to exchange it securely. Diffie-Hellman broke this cycle by exploiting computationally asymmetric functions.

**Q:** Formally define weak-privacy and strong-privacy for a key exchange protocol. How do they differ?
**A:** Weak-privacy (KE^weav): Pr[A(T_Π) = k] ≤ negl(n). The adversary, given only the transcript, cannot compute the actual key k exactly. Strong-privacy (KE^eav): Pr[b' = b] ≤ 1/2 + negl(n), where b indicates whether the adversary sees (T_Π, k) (b=1) or (T_Π, k_random) (b=0). The adversary cannot distinguish the actual key from a random key-space element. Strong-privacy is strictly stronger — it prevents learning any bit of k, not just the full key.

**Q:** What properties must E and F satisfy for the abstract DH protocol to achieve strong-privacy?
**A:** (1) E must be easy to compute; (2) Given α and E(β), F(α,β) is efficiently computable (and symmetrically with E(α) and β); (3) E must be a one-way function (hard to invert); (4) Given only E(α) and E(β), F(α, β) must be computationally indistinguishable from a uniformly random element of Y. Properties (1)-(3) suffice for weak-privacy; (4) is additionally needed for strong-privacy.

**Q:** Using the color-mixing analogy, explain the intuition behind DH key exchange.
**A:** Both S and R start with a publicly known "base color." S adds a secret color (α) to get a mixture E(α) = base+α and sends it to R. R adds a secret color (β) to get E(β) = base+β and sends it to S. S takes R's mixture E(β) and adds its secret α, obtaining base+α+β. R takes S's mixture E(α) and adds its secret β, also obtaining base+α+β. Both have the same final mixture. Eavesdroppers see only E(α) and E(β) — they cannot separate the mixtures to determine α or β (this is the hard inversion assumption), so they cannot reconstruct base+α+β.

**Q:** Why is strong-privacy a strictly harder notion to achieve than weak-privacy?
**A:** Weak-privacy only requires that the adversary cannot compute the exact key k from the transcript. It allows the adversary to learn partial information about k. Strong-privacy requires that k is computationally indistinguishable from a uniformly random key-space element — even learning a single bit of k is prohibited. Achieving strong-privacy requires stronger hardness assumptions (e.g., DDH vs. merely one-wayness/CDH for weak-privacy).

---

## Lecture 37: Key Exchange Protocols — Part II (One-Way Trapdoor Functions)

### Summary
- Introduces **one-way trapdoor functions (OWTF)** — a special type of OWF that is easy to invert given a secret "trapdoor" but hard to invert without it.
- A trapdoor function scheme T = (Gen, f, Inv): Gen outputs (pk, sk); f_{pk} is easy to compute (public); Inv_{sk} inverts f efficiently using trapdoor sk.
- Correctness: for all pk, sk ← Gen and all x, Inv_{sk}(f_{pk}(x)) = x. This forces f_{pk} to be injective (one-to-one).
- One-wayness: without sk, no poly-time adversary can invert f_{pk}(x) for random x with non-negligible probability.
- **One-Way Trapdoor Permutation (OWTP)**: Domain = co-domain (X = Y), so f_{pk} is a bijection; Inv never outputs ⊥.
- **Key exchange from OWTF (weak-privacy)**: R runs Gen to get (pk, sk); sends pk to S. S picks random x ∈ X, computes y = f_{pk}(x), sends y to R. R computes Inv_{sk}(y) = x. Both output x as the shared key.
- This protocol achieves weak-privacy: weak-privacy follows from one-wayness of f. The adversary seeing (pk, y = f_{pk}(x)) cannot recover x without sk.
- Does not achieve strong-privacy (does not require that x is computationally indistinguishable from random — only that it cannot be fully recovered).

### Key Definitions & Results

- **One-Way Function (OWF)**: f: X → Y is publicly known, easy to compute for all x ∈ X, and hard to invert: for any PPT A, Pr[A(f(x)) = x' : f(x') = f(x)] ≤ negl(n) where x ←_R X.

- **One-Way Trapdoor Function (OWTF) Scheme**: T = (Gen, f, Inv) over domain X and co-domain Y:
  - Gen (randomized): outputs (pk, sk).
  - f_{pk}: X → Y (deterministic, publicly computable).
  - Inv_{sk}: Y → X ∪ {⊥} (deterministic, requires trapdoor sk).
  - **Correctness**: ∀(pk,sk)←Gen, ∀x∈X: Inv_{sk}(f_{pk}(x)) = x. (Implies f_{pk} is injective; outputs ⊥ only for y ∉ range(f_{pk}).)
  - **One-wayness**: Modeled by Invert_{A,f}(n): challenger runs Gen → (pk,sk), picks x←_R X, computes y = f_{pk}(x), gives (pk, y) to A. A outputs x'. A wins if f_{pk}(x') = y. OWTF is one-way if Pr[A wins] ≤ negl(n) for all PPT A.

- **One-Way Trapdoor Permutation (OWTP)**: Special case where X = Y (same domain and co-domain) and f_{pk} is a bijection. Inv_{sk} never outputs ⊥ (every y ∈ Y has a unique preimage).

- **OWTF-based Key Exchange (weak-privacy)**:
  - Public: description of OWTF scheme T = (Gen, f, Inv).
  - R: runs (pk, sk) ← Gen; sends pk to S.
  - S: picks x ←_R X; computes y = f_{pk}(x); sends y to R.
  - R: computes x = Inv_{sk}(y).
  - Both output k = x.
  - **Correctness**: from OWTF correctness property.
  - **Weak-privacy**: Adversary sees (pk, y = f_{pk}(x)) but not sk. If adversary recovers x with non-negligible prob, it breaks one-wayness of f. So Pr[A recovers x] ≤ negl(n) by one-wayness.
  - **No strong-privacy**: The output x is a random element of X, but nothing guarantees x is computationally indistinguishable from random in the transcript. (An OWTP gives no guarantee that f_{pk}(x) is indistinguishable from a random element of Y.)

- **Why f_{pk} must be one-to-one**: Correctness requires Inv_{sk}(f_{pk}(x)) = x unambiguously. If two distinct inputs x_1 ≠ x_2 had f_{pk}(x_1) = f_{pk}(x_2), Inv cannot return a unique preimage, violating correctness.

### Q&A

**Q:** What distinguishes a one-way trapdoor function from a plain one-way function?
**A:** A plain OWF is hard to invert for anyone. A OWTF has an associated trapdoor (secret key sk): with sk, Inv_{sk} efficiently inverts f_{pk} on any range element. Without sk, f_{pk} is still a one-way function — computationally hard to invert. The trapdoor information enables efficient inversion for designated parties only.

**Q:** Why must a one-way trapdoor function be injective?
**A:** The correctness property requires Inv_{sk}(f_{pk}(x)) = x for all x. If f_{pk}(x_1) = f_{pk}(x_2) for x_1 ≠ x_2, then Inv_{sk} cannot return a unique preimage — it would have to return either x_1 or x_2 with some probability, contradicting deterministic correctness. Hence f_{pk} must be injective.

**Q:** Describe the OWTF-based key exchange protocol and prove it satisfies weak-privacy.
**A:** Protocol: R runs (pk, sk) ← Gen, sends pk to S. S picks x ←_R X, computes y = f_{pk}(x), sends y. R computes x = Inv_{sk}(y). Both output k = x. Weak-privacy proof: the adversary's transcript is (pk, y = f_{pk}(x)). By one-wayness of f_{pk}, no PPT adversary can compute x from (pk, y) without sk, except with negl(n) probability. This matches exactly the Invert_{A,f}(n) experiment, so weak-privacy holds by the one-wayness property of T.

**Q:** What is an OWTP and how does it differ from a general OWTF?
**A:** An OWTP is an OWTF where domain = co-domain (X = Y) and f_{pk} is a bijection (one-to-one AND onto). Since f_{pk} is surjective, every y ∈ Y has a unique preimage, so Inv_{sk} always outputs a valid x — it never outputs ⊥. A general OWTF need not be surjective; elements outside range(f_{pk}) map to ⊥ under Inv_{sk}.

**Q:** Why does the OWTF-based key exchange not achieve strong-privacy?
**A:** Strong-privacy requires that the shared key k = x be computationally indistinguishable from a uniformly random element of the key space K from the adversary's view (given the transcript). In the OWTF protocol, k = x is a random element of X, and the adversary sees y = f_{pk}(x). A OWTF only guarantees that x cannot be fully recovered from y — it does not guarantee that x "looks random" to the adversary. Distinguishing x from a random key may be feasible without computing x. Additional hardness (like DDH-type assumptions) is required for strong-privacy.

---

## Lecture 38: Cyclic Groups

### Summary
- Motivation: instantiate the abstract DH protocol concretely using finite algebraic structures.
- Integer exponentiation (E(α) = g^α over integers) fails: log is efficiently computable, and domains are infinite.
- **Group axioms**: closure, associativity, identity, inverse. Abelian groups additionally satisfy commutativity.
- Key examples: (ℤ, +) is an Abelian group; (ℝ\{0}, ×) is an Abelian group.
- **Multiplicative group mod p**: Z*_p = {1,...,p-1} with multiplication mod p is a cyclic group of order p-1 for prime p.
- **Additive group mod p**: Z_p = {0,...,p-1} with addition mod p is a cyclic group of order p.
- **Generator**: element g such that {g^0, g^1, ..., g^(q-1)} = G (all group elements, in some order).
- **Group exponentiation**: g^i in multiplicative group = g multiplied (mod p) i-1 times = g^i mod p. In additive group: i·g = i×g mod p.
- **Discrete logarithm**: For y ∈ G and generator g, DLog_g(y) = unique x ∈ {0,...,q-1} s.t. g^x = y. Obeys rules analogous to natural log.

### Key Definitions & Results

- **Group (G, o)**: Set G with operation o satisfying: (1) Closure: a,b ∈ G ⟹ a o b ∈ G; (2) Associativity: (a o b) o c = a o (b o c); (3) Identity: ∃ unique e ∈ G s.t. a o e = e o a = a for all a; (4) Inverse: ∀ a ∈ G, ∃ unique a^(−1) s.t. a o a^(−1) = e.

- **Abelian group**: Additional property: a o b = b o a (commutativity).

- **Cyclic group of order q**: A group G of size q with at least one generator g — an element such that {g^0, g^1, ..., g^(q−1)} = G.

- **Z*_p with multiplication mod p** (prime p): Elements {1,...,p−1}, operation a ·_p b = (ab) mod p. This is a cyclic group of order p−1. At least one generator exists (standard number theory result). Not all elements are generators (e.g., in Z*_5, element 4 generates only {1, 4}).

- **Z_p with addition mod p** (prime p): Elements {0,...,p−1}, operation a +_p b = (a+b) mod p. Cyclic group of order p (prime order). Every element except 0 (identity) is a generator (property of prime-order groups).

- **Group exponentiation** (multiplicative notation): g^0 = e (identity); g^1 = g; g^i = g^(i−1) o g (group operation applied i−1 times). Key identity: g^m o g^n = g^(m+n); (g^m)^n = g^(mn). If g is generator: g^i = g^(i mod q).

- **Discrete Logarithm (DLog)**: Given cyclic group G of order q with generator g and element y ∈ G, DLog_g(y) is the unique x ∈ {0,...,q−1} s.t. g^x = y. Properties: DLog_g(e) = 0; DLog_g(h^r) = r · DLog_g(h) mod q; DLog_g(h_1 · h_2) = (DLog_g(h_1) + DLog_g(h_2)) mod q. If g^x = y and x may exceed q, then DLog_g(y) = x mod q.

- **Why cyclic**: After g^(q−1), the next power g^q = g^0 = e, and the sequence repeats — hence the name "cyclic."

### Q&A

**Q:** What is a cyclic group and how is the generator defined?
**A:** A cyclic group of order q is a group G with |G| = q that has at least one generator g. A generator g is an element such that the set {g^0, g^1, ..., g^(q−1)} equals all of G (in some order). This means every element of G can be expressed as a power of g. For Z*_5, the element 2 is a generator because {2^0, 2^1, 2^2, 2^3} = {1, 2, 4, 3} = Z*_5.

**Q:** In Z*_p (multiplication mod p), compute the group order and identify when every element is a generator.
**A:** Z*_p has order p−1 (elements 1 to p−1). Not every element is a generator — only some elements generate the full group. For example, in Z*_5, the element 4 generates only {1, 4} since 4^0=1, 4^1=4, 4^2=1, ... In contrast, in Z_p (additive group, prime order p), every non-identity element is a generator. This is because any group of prime order q has the property that every non-identity element generates the whole group (order divides q, and if non-trivial, must equal q).

**Q:** Define discrete logarithm and state two of its algebraic properties.
**A:** DLog_g(y) for a cyclic group G with generator g is the unique x ∈ {0,...,q−1} such that g^x = y. Properties: (1) DLog_g(h^r) = r · DLog_g(h) mod q — raising h to power r multiplies its discrete log by r; (2) DLog_g(h_1 · h_2) = DLog_g(h_1) + DLog_g(h_2) mod q — the discrete log of a product is the sum of discrete logs.

**Q:** Why is integer exponentiation (E(α) = g^α over integers, real g) not suitable for the DH protocol?
**A:** Two problems: (1) The function E(α) = g^α over integers is easily invertible — α = log_g(E(α)) is computable in polynomial time using standard logarithm algorithms. So E is not a one-way function, destroying security. (2) The domain of α is unbounded (all integers), making the construction impractical — we need finite domains for computational purposes. Working in finite cyclic groups (mod p) fixes both issues.

**Q:** What is the key identity g^i = g^(i mod q) in a cyclic group of order q? Why does it hold?
**A:** In a cyclic group G of order q with generator g, after q repeated group operations the sequence returns to the identity: g^q = e = g^0. So for any i ≥ q, g^i = g^(i mod q). This is analogous to the periodicity of the group under repeated application of the group operation. It implies discrete log computations can always be done modulo q.

---

## Lecture 39: Cryptographic Hardness Assumptions in Cyclic Groups

### Summary
- Three hardness assumptions in cyclic groups, ordered from weakest to strongest in terms of **assumption strength** (and from hardest to easiest in terms of **problem difficulty**):
  1. **Discrete Logarithm (DLog) assumption** — hardest problem, mildest assumption.
  2. **Computational Diffie-Hellman (CDH) assumption** — medium.
  3. **Decisional Diffie-Hellman (DDH) assumption** — easiest problem, strongest assumption.
- Implication chain: DLog breaks → CDH breaks; CDH breaks → DDH breaks. Reverse implications unknown/false.
- **Concrete DH key exchange**: S picks α, computes g^α; R picks β, computes g^β; they exchange; both compute g^(αβ). Weak-privacy ← CDH assumption; Strong-privacy ← DDH assumption.
- **Limitations of DH**: The shared key g^(αβ) is a group element, not a bit string. Fix: apply a KDF. Also, DH only resists passive eavesdroppers; active adversaries (MITM) can break it.

### Key Definitions & Results

- **DLog Assumption**: Given (G, g, q, u = g^α) for random α ←_R Z_q, no PPT adversary can compute α with non-negligible probability. Experiment DLog_{A,G}(n): adversary is given (g, u = g^α); wins if it outputs α' with g^(α') = u. DLog assumption holds if Pr[win] ≤ negl(n).

- **Diffie-Hellman Function**: DH_g(u, v) = g^(DLog_g(u) · DLog_g(v)) = g^(αβ) where u = g^α, v = g^β.

- **CDH Assumption**: Given (G, g, q, u = g^α, v = g^β) for random α, β ←_R Z_q, no PPT adversary can compute g^(αβ) with non-negligible probability. Experiment CDH_{A,G}(n): adversary outputs w; wins if w = g^(αβ). CDH assumption holds if Pr[win] ≤ negl(n).

- **DH Triple**: (g^α, g^β, g^γ) is a DH triple if γ = αβ (mod q). A random triple is (g^α, g^β, g^γ) where γ is independent of α, β.

- **DDH Assumption**: No PPT adversary can distinguish a DH triple (g^α, g^β, g^(αβ)) from a random triple (g^α, g^β, g^γ) for random α, β, γ. Experiment DDH_{A,G}(n): b ←_R {0,1}; if b=1, w = g^(αβ); if b=0, w = g^γ; adversary sees (g^α, g^β, w) and outputs b'. Wins if b' = b. DDH holds if Pr[win] ≤ 1/2 + negl(n).

- **Implication: DLog ⟹ CDH** (if DLog is easy, CDH is easy): Given (g^α, g^β), compute α = DLog_g(g^α) and β = DLog_g(g^β) in poly time, then compute g^(αβ). Contrapositive: CDH hard ⟹ DLog hard.

- **Implication: CDH ⟹ DDH** (if CDH is easy, DDH is easy): Given (g^α, g^β, w), compute g^(αβ) using CDH solver; compare with w; if equal, output b'=1 (DH triple), else b'=0. Contrapositive: DDH hard ⟹ CDH hard.

- **Assumption strength hierarchy** (from mildest to strongest): DLog assumption < CDH assumption < DDH assumption. (Note: "assumption strength" and "problem difficulty" are inversely related — the DDH problem is the easiest to solve, so assuming it's hard is the strongest assumption.)

- **Concrete DH Key Exchange**:
  - Public: cyclic group G of order q, generator g.
  - S: α ←_R Z_q; sends g^α.
  - R: β ←_R Z_q; sends g^β.
  - S: k = (g^β)^α = g^(αβ).
  - R: k = (g^α)^β = g^(αβ).
  - Weak-privacy under CDH; Strong-privacy under DDH.

- **DH Limitation — key type**: g^(αβ) ∈ G is a group element, not a uniform bit string. Apply KDF: k = KDF(g^(αβ)) to get a uniform bit string usable as a symmetric key.

- **DH Limitation — active security**: DH only resists passive eavesdroppers. Active adversaries can impersonate or MITM. Real-world protocols augment DH with authentication.

### Q&A

**Q:** State the DLog, CDH, and DDH assumptions and their relationship.
**A:** DLog: given g^α for random α, it is hard to compute α. CDH: given (g^α, g^β) for random α, β, it is hard to compute g^(αβ). DDH: it is hard to distinguish (g^α, g^β, g^(αβ)) from (g^α, g^β, g^γ) for random α, β, γ. Implications: DLog easy ⟹ CDH easy (recover α, β, compute g^(αβ)); CDH easy ⟹ DDH easy (compute g^(αβ), compare with w). Reverses are not known/false. Assumption strength (hardest to assume): DDH > CDH > DLog.

**Q:** Describe the concrete Diffie-Hellman key exchange protocol steps.
**A:** Public setup: cyclic group G of order q with generator g. (1) S picks α ←_R Z_q, computes g^α, and sends it to R over the public channel. (2) R picks β ←_R Z_q, computes g^β, and sends it to S. (3) S computes k_S = (g^β)^α = g^(αβ). (4) R computes k_R = (g^α)^β = g^(αβ). Both parties now share k = g^(αβ). An eavesdropper sees only g^α and g^β; recovering g^(αβ) is the CDH problem.

**Q:** Why does the concrete DH protocol achieve weak-privacy under CDH but requires DDH for strong-privacy?
**A:** Weak-privacy requires that an eavesdropper cannot compute the key g^(αβ) from (g^α, g^β) — this is exactly the CDH problem. Strong-privacy requires that g^(αβ) is computationally indistinguishable from a random group element to the eavesdropper — this is the DDH problem (distinguishing a DH triple from a random triple). So weak-privacy needs CDH; strong-privacy needs DDH, which is a stronger assumption.

**Q:** Why does the DH protocol need a KDF applied to the shared key?
**A:** The shared value g^(αβ) is a group element, not a uniform bit string. Symmetric cryptographic primitives (AES, HMAC, etc.) require a uniformly random bit-string key. Even if DDH holds, g^(αβ) may have non-uniform bit distribution or algebraic structure. Applying a KDF (e.g., k = H(g^(αβ)) in ROM) extracts a pseudorandom bit string from the high-entropy group element, producing a key suitable for symmetric primitives.

**Q:** If CDH holds in a group G, does DLog also hold in G? What about the converse?
**A:** Yes: CDH hard ⟹ DLog hard (contrapositive of "DLog easy ⟹ CDH easy"). If DLog were easy, one could compute α and β from g^α and g^β in poly time, then compute g^(αβ) easily — breaking CDH. Converse (DLog hard ⟹ CDH hard): Unknown/not proved. We believe there may be groups where CDH is easier than DLog — perhaps g^(αβ) can be computed without knowing α or β individually. Hence CDH is a strictly stronger assumption than DLog.

---

## Lecture 40: Candidate Cyclic Groups for Cryptography — Part I

### Summary
- Not all cyclic groups are suitable for cryptography based on DLog/CDH/DDH hardness.
- **Inappropriate group 1**: Z*_p with multiplication mod p. DLog is believed hard (for large p), but DDH is **not** hard in general → unsuitable for DH key exchange (which needs DDH for strong-privacy).
- **Inappropriate group 2**: Z_p with addition mod p. Prime order (good), every non-identity element is a generator (good), but DLog is trivially easy (multiply by g^(−1) mod p to recover α) → completely unusable.
- **Suitable group**: Prime-order cyclic subgroup G of Z*_p. Construction: primes p = rq + 1 (p and q public); G = {h^r mod p : h ∈ Z*_p}. This is a cyclic subgroup of order q (prime). Every non-identity element of G is a generator. DLog, CDH, DDH all believed hard for large p, q.
- To achieve AES-128-equivalent security: set q as a 256-bit prime (class I algorithms take ~2^128 steps), but must also set p as a 2048-bit prime (to defeat class II algorithms — index calculus type). This makes computations expensive (mod 2048-bit prime).
- Next lecture: elliptic curve groups as an alternative with much smaller parameters.

### Key Definitions & Results

- **Unsuitable Group 1 — Z*_p (multiplicative, mod p)**:
  - Order p−1 (not prime since p prime ⟹ p−1 even).
  - DLog is believed hard for large p.
  - DDH is NOT hard in Z*_p in general (specific attacks exist).
  - Since DH strong-privacy requires DDH hardness, Z*_p is unsuitable for DH key exchange.

- **Unsuitable Group 2 — Z_p (additive, mod p)**:
  - Prime order p (good). Every non-zero element is a generator (good — no need for generator-finding algorithm).
  - DLog is trivially easy: given u = α·g mod p, compute α = u · g^(−1) mod p (multiplicative inverse of g mod p, computable by extended Euclidean algorithm). So DLog runs in poly time with probability 1.
  - Since DLog is easy, CDH and DDH are also easy → completely unusable.

- **Suitable Group — Prime-Order Cyclic Subgroup of Z*_p**:
  - Let p, q be primes with p = rq + 1 (r also public).
  - Define G = {h^r mod p : h ∈ Z*_p} (set of all r-th power residues mod p).
  - G is a cyclic group of order q (prime) — established by number theory.
  - Since |G| = q is prime, every non-identity element of G is a generator.
  - DLog, CDH, DDH are all believed very hard in G for sufficiently large p, q.
  - Efficient algorithms for picking random elements from G and for group exponentiation.

- **Example (p = 11, q = 5, r = 2)**: p = 2×5+1 = 11. G = {h^2 mod 11 : h ∈ Z*_11} = {1, 3, 4, 5, 9}. This is a cyclic subgroup of order 5 of Z*_11. (Each element has two square roots mod 11.)

- **Two classes of DLog algorithms for this subgroup**:
  - **Class I (baby-step giant-step / Pollard's rho)**: Complexity ~√q = 2^(n/2) where |q| = n bits. For n = 256, complexity ~2^128 (equivalent to AES-128 security).
  - **Class II (index calculus / sub-exponential)**: Complexity ~2^(poly_log(ℓ)) where ℓ = |p| in bits. As of 2016, these can solve DLog for ℓ = 768 bits. Recommended minimum: ℓ = 2048 bits.

- **Security parameter choices**: To defeat both algorithm classes simultaneously: q should be 256-bit prime AND p should be 2048-bit prime. This means computations are done modulo a 2048-bit number — expensive.

- **Motivation for elliptic curves**: The need for 2048-bit p makes the prime-subgroup approach computationally slow. Elliptic curve groups provide similar hardness assumptions with much shorter parameters (e.g., 256-bit key sizes provide the same security level).

### Q&A

**Q:** Why is Z*_p (multiplicative mod p) inappropriate for DH key exchange despite DLog being hard?
**A:** DH strong-privacy requires the DDH problem to be hard in the group. While DLog is believed hard in Z*_p for large p, DDH is NOT hard in Z*_p in general — there exist efficient algorithms to distinguish DH triples from random triples in this group (related to the Legendre symbol for quadratic residuosity). Since strong-privacy of DH requires DDH hardness, Z*_p is unsuitable for DH key exchange.

**Q:** Why is Z_p (additive mod p) unsuitable despite being a prime-order cyclic group?
**A:** While Z_p has nice properties (prime order p, every non-zero element is a generator), the DLog problem is trivially solvable in poly time: given u = α·g mod p, compute α = u · g^(−1) mod p using the multiplicative inverse of g modulo p (computed by the extended Euclidean algorithm in poly time). Since DLog is easy, CDH and DDH are also easy, making this group completely unusable for any cryptographic primitive relying on these hardness assumptions.

**Q:** Describe the prime-order cyclic subgroup construction and why it is preferred.
**A:** Let p and q be primes with p = rq + 1 (r public). Define G = {h^r mod p : h ∈ Z*_p}. By number theory, G is a cyclic subgroup of Z*_p of prime order q. Key properties: (1) |G| = q (prime) ⟹ every non-identity element is a generator; (2) DLog, CDH, DDH are all believed hard in G for large p, q; (3) Efficient algorithms exist for sampling random elements and performing group exponentiation in G. These properties make G suitable for DH and other cryptographic protocols.

**Q:** What parameter sizes are required for the prime-order subgroup construction to achieve AES-128-equivalent security, and why?
**A:** Two conditions must be satisfied simultaneously: (1) q must be a 256-bit prime — this defeats Class I algorithms (complexity ~√q ≈ 2^128); (2) p must be a 2048-bit prime — this defeats Class II algorithms (index calculus, whose complexity is sub-exponential in ℓ = |p|; ℓ < 2048 is broken as of 2016). Together: computations are done modulo a 2048-bit prime, making each modular multiplication expensive.

**Q:** For p = 11 and r = 2, q = 5, what is the prime-order subgroup G of Z*_11?
**A:** G = {h^2 mod 11 : h ∈ {1,...,10}}. Computing: 1^2=1, 2^2=4, 3^2=9, 4^2=5 (16 mod 11=5), 5^2=3 (25 mod 11=3), 6^2=3, 7^2=5, 8^2=9, 9^2=4, 10^2=1. So G = {1, 3, 4, 5, 9}. This is a cyclic subgroup of Z*_11 of order 5 (prime). Every non-identity element is a generator. For instance: 3^0=1, 3^1=3, 3^2=9, 3^3=5 (27 mod 11=5), 3^4=4 (81 mod 11=4) — all 5 elements are generated.

---

## Quick Reference: Critical Theorem Summary

| Result | Statement |
|---|---|
| PRG in ROM | G(x) = H(x) is a PRG if H is modeled as ROM |
| Hash Commitment — Binding | Follows from collision-resistance (standard model) |
| Hash Commitment — Hiding | Requires ROM; proof uses secret randomness s |
| KDF Security | H(m) is a uniform key in ROM if m has L-bit min-entropy; Pr[adversary hits m] ≤ q/2^L |
| EtA → AE | EtA with CPA-secure + strong-CMA-secure MAC always yields AE |
| E&A ↛ AE | Fails if MAC is deterministic (tag leaks plaintext identity) |
| AtE ↛ AE | Fails with CBC (padding oracle attack via error-message timing) |
| DLog ⟹ CDH | If DLog easy, CDH easy; CDH hard ⟹ DLog hard |
| CDH ⟹ DDH | If CDH easy, DDH easy; DDH hard ⟹ CDH hard |
| DH weak-privacy | Follows from CDH assumption |
| DH strong-privacy | Follows from DDH assumption |
| Z_p (additive) | DLog trivially easy (multiply by g^{-1} mod p) — unusable |
| Z*_p (multiplicative) | DLog hard (believed), DDH NOT hard — unsuitable for DH |
| Prime-order subgroup G of Z*_p | DLog/CDH/DDH all believed hard; suitable for DH |
| Security parameters | q = 256-bit prime, p = 2048-bit prime → AES-128 equivalent |

---

**Good luck on your exam!** Focus especially on: ROM properties (extractability, programmability), the three composition approaches and why only EtA works, the DLog/CDH/DDH hierarchy, the concrete DH protocol steps, and why certain groups (Z_p additive, Z*_p multiplicative) are or are not suitable for cryptographic use.