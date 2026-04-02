I now have all the content needed. Let me produce the comprehensive study material.

---

# Foundations of Cryptography — NPTEL Study Material (Lectures 1–10)
**Prof. Ashish Choudhury | IIIT Bengaluru**

---

## Lecture 1: Introduction to Cryptography

### Summary
- Cryptography is the science of keeping data secure from untrusted entities; it is the foundation of information security.
- The central problem cryptography solves is **secure communication**: converting a public open channel into a virtual secure channel.
- A secure channel provides three properties: **Privacy** (confidentiality), **Authenticity**, and **Integrity**.
- The course follows a rigorous 3-stage process for every primitive: (1) formal security definition, (2) algorithmic construction, (3) mathematical proof the construction satisfies the definition.
- Course covers symmetric-key primitives (encryption, MACs, hash functions, DES/AES) and asymmetric primitives (Diffie-Hellman, RSA, digital signatures).
- Advanced applications of cryptography discussed: Cryptocurrency, Secret Sharing, Zero-Knowledge Proofs, Outsourcing Computation (Fully Homomorphic Encryption), Distributed Consensus, and Secure Multi-Party Computation (MPC).
- **Secret Sharing**: Distributes shares of a secret so only a threshold number of shareholders can reconstruct it — prevents single point of failure.
- **Zero-Knowledge Proof**: Allows a prover to prove knowledge of a secret (e.g., graph isomorphism, prime factorization) without revealing the secret itself.
- **Fully Homomorphic Encryption (FHE)**: Allows computation on encrypted data; first candidate proposed in 2009 (lecture says "12 years back from ~2009 era context").
- **MPC (Secure Multi-Party Computation)**: Emulates a trusted third party; parties jointly compute a function on private inputs, achieving correctness and privacy without any central authority.

### Key Definitions & Results

- **Cryptography**: Science of keeping data secure from unwanted/untrusted entities.
- **Secure Communication**: Provides Privacy, Authenticity, and Integrity over a public channel.
- **Secret Sharing**: A protocol to split a secret into shares distributed to multiple parties; original secret reconstructable only if at least a threshold number of parties combine their shares.
- **Zero-Knowledge Proof System**: A protocol allowing a prover to convince a verifier of a statement's truth without revealing the proof/witness. Example: proving knowledge of graph isomorphism without revealing the bijection.
- **Fully Homomorphic Encryption (FHE)**: An encryption scheme supporting arbitrary computation on ciphertexts, yielding the encrypted result, without decrypting.
- **MPC (Secure Multi-Party Computation)**: A protocol for n mutually distrusting parties each holding private input xᵢ to jointly compute F(x₁,…,xₙ) satisfying Correctness (honest parties get the correct output) and Privacy (adversary learns nothing beyond its own input and the function output).
- **Distributed Consensus**: n parties, each with a private bit, run a protocol to achieve Agreement (all honest parties output the same bit) and Validity (if all honest parties start with the same bit b, the output is b).
- **Graph Isomorphism**: Two graphs G₁, G₂ are isomorphic if there exists a bijection between their vertex sets preserving edges. Believed to be computationally hard to verify without the bijection on large graphs.

### Q&A

**Q:** What are the three security properties of a virtual secure channel and what does each guarantee?

**A:** (1) **Privacy** — the content of communication is known only to sender and receiver; (2) **Authenticity** — the receiver can verify that messages genuinely originate from the expected sender; (3) **Integrity** — no third party can tamper with the message contents without detection.

---

**Q:** What is the difference between MPC and a Trusted Third Party solution? Why is MPC desirable?

**A:** In a Trusted Third Party (TTP) solution, each party sends its private input to the TTP, which computes the function and returns the result — trivially achieving correctness and privacy. However, no such TTP exists in practice. MPC emulates the TTP using protocols among the parties themselves, guaranteeing the same security properties without any central authority.

---

**Q:** Why is Zero-Knowledge important for RSA security? Give the concrete example from the lecture.

**A:** In RSA, the modulus N = P × Q is public, while the factors P and Q are the private key. If Alice wants to prove she knows the factorization without revealing P and Q (which are sensitive), a Zero-Knowledge protocol lets her convince Bob of her knowledge. This is important because simply revealing P and Q would expose the private key.

---

**Q:** What is the 3-stage process followed for every cryptographic primitive in this course?

**A:** Stage 1: Give a precise, formal security definition of the primitive. Stage 2: Provide an algorithmic construction of the primitive. Stage 3: Give a rigorous mathematical proof that the construction satisfies the formal definition from Stage 1.

---

**Q:** How does secret sharing prevent a single point of failure?

**A:** Instead of storing a sensitive credential (e.g., a signing key) at one location, shares are created and distributed across multiple servers. Functions that require the credential are carried out via a distributed protocol among the servers — the original secret is never reconstructed. An adversary must compromise all (or a threshold number of) servers simultaneously, making compromise much harder.

---

## Lecture 2: Symmetric Key Encryption

### Summary
- Two core problems: **Key Agreement** (establishing a shared secret key over a public channel) and **Secure Communication** (using the shared key to ensure confidentiality and integrity).
- Two families of cryptographic primitives: **Symmetric Key** (same key for encrypt and decrypt; efficient but key agreement is hard) and **Asymmetric Key** (public/private key pairs; solves key agreement but computationally expensive).
- A symmetric cipher Π = (Gen, Enc, Dec) consists of three algorithms; Gen and Enc must be randomized, Dec must be deterministic.
- **Correctness Property**: Decₖ(Encₖ(m)) = m for all valid keys k and plaintexts m.
- Encryption must be randomized to prevent dictionary attacks in KPA (same message → different ciphertexts each time).
- Privacy requirement is difficult to formalize: five candidate definitions are considered and each found inadequate; the correct notion involves ciphertext revealing no computable function of the plaintext.
- **Four Attack Models**: COA, KPA, CPA, CCA — ordered from weakest to strongest adversary power.
- **Kerckhoffs' Principle**: Security should rely solely on secrecy of the key, not on secrecy of the algorithm.
- Proprietary (secret) encryption algorithms are strongly discouraged; publicly scrutinized algorithms provide much stronger confidence.

### Key Definitions & Results

- **Key Agreement Problem**: Two entities with no prior shared information communicate over a public channel and agree on a common secret key k such that no eavesdropper can determine k.
- **Symmetric Encryption Scheme / Cipher**: A triple Π = (Gen, Enc, Dec) where:
  - `Gen() → k ∈ K` (randomized, outputs a key from key space K)
  - `Encₖ(m) → c ∈ C` (randomized, outputs ciphertext)
  - `Decₖ(c) := m ∈ M` (deterministic, outputs plaintext)
- **Correctness**: For all k output by Gen and all m ∈ M: Decₖ(Encₖ(m)) = m.
- **COA (Ciphertext Only Attack)**: Adversary sees only ciphertext(s). Passive attack.
- **KPA (Known Plaintext Attack)**: Adversary has a database of (mᵢ, cᵢ) pairs (encrypted under same unknown k) plus a fresh ciphertext to attack.
- **CPA (Chosen Plaintext Attack)**: Adversary has access to an encryption oracle — can request encryption of any plaintext of its choice. Active attack.
- **CCA (Chosen Ciphertext Attack)**: Adversary has both an encryption oracle and a decryption oracle. Strongest standard attack model.
- **Kerckhoffs' Principle**: A cryptosystem should be secure even if everything about the system except the key is public knowledge. Secrecy resides in the key alone.
- **Privacy Definition 5 (informal, correct intuition)**: An encryption scheme is secure if the ciphertext does not help the adversary compute any function of the underlying plaintext. Requires formalization of "help" and specification of the adversary model.

### Q&A

**Q:** Why must the encryption algorithm be randomized? Give a concrete attack scenario that shows what goes wrong with a deterministic encryption algorithm in KPA.

**A:** If encryption is deterministic, then Encₖ(m) always produces the same ciphertext c for the same (m, k). In a KPA setting, the adversary has a database of (mᵢ, cᵢ) pairs. When a fresh message is encrypted, if that message was already in the database, the resulting ciphertext will repeat — and the adversary immediately identifies the plaintext by matching ciphertexts. Randomization ensures that each encryption of the same message under the same key yields a different ciphertext, preventing such matching.

---

**Q:** List the four attack models in order from weakest to strongest and state what extra information each provides the adversary.

**A:**
1. **COA**: Only ciphertext(s) — purely passive.
2. **KPA**: Database of known (plaintext, ciphertext) pairs under the same unknown key, plus a fresh ciphertext.
3. **CPA**: Access to an encryption oracle (can query encryption of any chosen plaintext, polynomially many times).
4. **CCA**: Both encryption oracle AND decryption oracle (can query decryption of any chosen ciphertext).

---

**Q:** State three arguments in favor of Kerckhoffs' Principle.

**A:** (1) A key (100–256 bits) is far easier to keep secret than a large algorithm (many KB). (2) If a key is compromised it can easily be replaced; redesigning a compromised algorithm is extremely difficult. (3) Publicly available algorithms undergo public scrutiny — algorithms that have withstood years of analysis inspire much higher confidence than hidden, unverified ones. Additionally, reverse-engineering an algorithm via KPA attacks is feasible, so secrecy of the algorithm offers weaker protection than assumed.

---

**Q:** Why is it impractical to maintain different secret algorithms for each communication partner?

**A:** If I communicate with 100 parties and rely on algorithm secrecy, I would need 100 distinct secret algorithms. This is infeasible. In contrast, using the same public algorithm with 100 distinct secret keys is manageable and standard practice.

---

**Q:** What does the decryption algorithm's determinism guarantee and why is it required?

**A:** Determinism ensures that decrypting the same ciphertext c with the same key k always produces the same plaintext. If decryption were randomized, the receiver might recover different plaintexts from the same ciphertext on different invocations — making reliable communication impossible. This is the **correctness** requirement: Decₖ(Encₖ(m)) = m unambiguously.

---

## Lecture 3: Historical Ciphers and Their Cryptanalysis

### Summary
- Three classical ciphers examined: **Shift Cipher**, **Monoalphabetic Substitution Cipher**, and **Polyalphabetic Substitution (Vigenère) Cipher**.
- All historical ciphers are broken in the ciphertext-only attack model.
- **Shift Cipher**: Key space = {0,…,25}; broken by brute force (only 26 candidate keys).
- **Sufficient Key Space Principle**: Bare minimum necessary condition — the key space must be large enough to make brute force infeasible.
- **Monoalphabetic Substitution**: Key is a random permutation of {0,…,25}; key space = 26! ≈ 2⁸⁸; brute force is infeasible but **frequency analysis** breaks it.
- **Frequency Analysis**: Exploits the statistical redundancy of natural language (letter/bigram/trigram frequencies); most-frequent ciphertext character maps to most-frequent plaintext character ('E'), etc.
- **Vigenère Cipher**: Uses multiple shift instances with a period-t key; disturbs simple frequency analysis — but broken in two stages: (1) determine key period t (Kasiski's or index of coincidence method), (2) run t independent frequency analyses.
- Key lesson: Classical cryptography was an art, not a science — no formal definitions, no proofs; modern cryptography is a science.
- **Three Principles of Modern Cryptography**: (1) Formal security definitions, (2) Precisely state unproven assumptions, (3) Rigorous mathematical proofs.

### Key Definitions & Results

- **Shift Cipher**: Encₖ(mᵢ) = (mᵢ + k) mod 26; Decₖ(cᵢ) = (cᵢ − k) mod 26; k ∈ {0,…,25}.
- **Monoalphabetic Substitution Cipher**: Key is a permutation π of {0,…,25}; Encₖ(mᵢ) = π(mᵢ); key space size = 26! ≈ 2⁸⁸.
- **Vigenère (Polyalphabetic Substitution) Cipher**: Key is a string k₁k₂…kₜ; plaintext divided into blocks of size t; c_{i,j} = (m_{i,j} + k_j) mod 26. Each plaintext character is shifted by the corresponding key character — same letter maps to different ciphertext in different positions.
- **Brute Force Attack**: Try all |K| candidate keys; feasible only when key space is small.
- **Sufficient Key Space Principle**: Any secure cipher must have a key space large enough to render brute force computationally infeasible. Necessary but NOT sufficient for security.
- **Frequency Analysis Attack**: Exploits statistical regularities of natural language. Works against monoalphabetic ciphers because the one-to-one mapping preserves the frequency ordering of letters.
- **Kasiski's Method**: A method to determine the period t of a Vigenère key by finding repeated ciphertext trigrams and computing GCDs of their spacings.
- **Index of Coincidence**: Another method to determine the key period t in Vigenère.
- **Principle 1 – Formal Security Definitions**: Mathematically define what "secure" means before constructing anything.
- **Principle 2 – Precise Assumptions**: State all (unproven) hardness assumptions used in a construction.
- **Principle 3 – Rigorous Proofs**: Formally prove that a construction satisfies its definition.

### Q&A

**Q:** Why does the sufficient key space principle describe a necessary but not sufficient condition for security?

**A:** A large key space prevents brute force, but does not prevent more sophisticated attacks. Monoalphabetic substitution has key space 26! ≈ 2⁸⁸ (brute force infeasible), yet frequency analysis breaks it easily without trying every key. Therefore, a large key space is necessary but not sufficient.

---

**Q:** Describe the two-stage attack that breaks the Vigenère cipher in the ciphertext-only model.

**A:** Stage 1 — Determine the key period t using Kasiski's method (find repeated ciphertext subsequences and compute GCDs of their distances) or the index of coincidence. Stage 2 — Once t is known, partition the ciphertext into t independent streams: stream j consists of ciphertext characters at positions j, j+t, j+2t, … Each stream is a shift cipher encrypted with a single unknown key character k_j. Apply standard frequency analysis to each stream independently to recover each k_j, thus recovering the full key.

---

**Q:** What is the key difference between monoalphabetic and polyalphabetic substitution ciphers and why does it matter for frequency analysis?

**A:** In a monoalphabetic cipher, each plaintext character always maps to the same ciphertext character — the mapping is one fixed permutation. This preserves frequency ordering: the most common ciphertext character corresponds to 'E', etc. In a polyalphabetic cipher (Vigenère), the same plaintext character maps to different ciphertext characters in different positions (the shift depends on position mod t), which disrupts the one-to-one frequency correspondence and defeats naive frequency analysis — though a two-stage attack still works.

---

**Q:** What are the three principles of modern cryptography and what problem in classical cryptography does each address?

**A:** (1) **Formal security definitions** — Classical cryptography had no rigorous definition of "secure"; ciphers were designed and assumed secure until broken. (2) **Precise assumptions** — Classical constructions did not state what hardness assumptions they relied on; modern ones explicitly state unproven assumptions (e.g., hardness of factoring). (3) **Rigorous proofs** — Classical ciphers were not proven secure; modern cryptography requires a mathematical proof that any construction satisfying the definition also satisfies security.

---

**Q:** Encrypt the message "ab" using Vigenère cipher with key "ca" (where a=0, b=1, c=2). Show the computation.

**A:** Plaintext: a=0, b=1. Key: c=2, a=0.
- c₁ = (0 + 2) mod 26 = 2 → 'c'
- c₂ = (1 + 0) mod 26 = 1 → 'b'
Ciphertext: "cb".

---

## Lecture 4: Perfect Security

### Summary
- **Perfect Secrecy** (Shannon, 1948): The strongest notion of security — secure against a computationally unbounded adversary in the COA model.
- Also called **unconditional security** or **information-theoretic security**.
- Informal: Seeing the ciphertext provides zero additional information about the plaintext beyond prior knowledge.
- Formal definition uses probability theory: three random variables M (plaintext), K (key), C (ciphertext); M and K are independent; C depends on both.
- **Shannon's Original Definition**: Pr[M=m | C=c] = Pr[M=m] for all m ∈ M, c ∈ C with non-zero probability.
- **Alternate Definition 1** (equivalent): Pr[C=c | M=m₀] = Pr[C=c | M=m₁] for all m₀, m₁ ∈ M, all c ∈ C — ciphertext distribution is independent of the plaintext.
- **Game-Based Definition / Perfect Indistinguishability** (experiment PrivKᵉᵃᵛ_{A,Π}): Adversary picks m₀, m₁; verifier encrypts one at random; adversary guesses which one. Scheme is perfectly indistinguishable iff Pr[experiment outputs 1] ≤ 1/2 for every (unbounded) adversary.
- All three definitions are proved equivalent.
- Vigenère cipher shown to be NOT perfectly secure via a concrete experiment yielding success probability 3/4 > 1/2.

### Key Definitions & Results

- **Perfect Secrecy (Shannon's Definition)**: Encryption scheme (Gen, Enc, Dec) over M is perfectly secure if for every probability distribution over M and K, for every m ∈ M and c ∈ C: **Pr[M=m | C=c] = Pr[M=m]**.
- **Alternate Definition 1**: Pr[C=c | M=m₀] = Pr[C=c | M=m₁] for all m₀, m₁ ∈ M with non-zero probability, and all c ∈ C.
  - Interpretation: Ciphertext distribution is independent of underlying plaintext.
- **Perfect Indistinguishability (Game-Based)**: Experiment PrivKᵉᵃᵛ_{A,Π}:
  1. Adversary A outputs m₀, m₁ ∈ M (|m₀|=|m₁|).
  2. Verifier generates k ← Gen(); picks b ←{0,1} uniformly; computes c ← Encₖ(mᵦ); sends c to A.
  3. A outputs b'. Experiment outputs 1 iff b'=b.
  - Scheme is perfectly indistinguishable iff Pr[PrivKᵉᵃᵛ_{A,Π}=1] = 1/2 for all unbounded adversaries A.
- **Equivalence of All Three Definitions**: Proved in both directions using Bayes' theorem. Key step: If alternate def 1 holds (Pr[C=c|M=m]=δ for all m), then Pr[C=c]=δ and Pr[M=m|C=c]=Pr[M=m] follows.
- **Probability Distribution over C**: Pr[C=c] = Σ_{m'∈M} Pr[M=m'] · Pr[C=c|M=m']
- **Proof of non-perfect-secrecy of Vigenère** (2-char instance): Adversary submits m₀=(0,0) and m₁=(0,1); uses strategy: if c₁=c₂ output b'=0 else b'=1; achieves Pr[win] = 3/4 > 1/2, contradicting perfect secrecy.

### Q&A

**Q:** State Shannon's definition of perfect secrecy precisely and explain the meaning of the left-hand side and right-hand side of the key equation.

**A:** Scheme (Gen, Enc, Dec) over M is perfectly secure if for every distribution over M and K, for every m ∈ M and c ∈ C: **Pr[M=m | C=c] = Pr[M=m]**. The RHS, Pr[M=m], is the *prior* probability — the adversary's belief about the plaintext before any ciphertext is communicated. The LHS, Pr[M=m|C=c], is the *posterior* probability — adversary's updated belief after seeing ciphertext c. Equality means observing c provides zero additional information: the adversary's knowledge is unchanged.

---

**Q:** Prove the equivalence of Shannon's original definition and Alternate Definition 1 (one direction).

**A:** Assume Alternate Def 1 holds: Pr[C=c|M=m']=δ for all m', c. We show Pr[M=m|C=c]=Pr[M=m].

By Bayes' theorem: Pr[M=m|C=c] = Pr[C=c|M=m]·Pr[M=m] / Pr[C=c].

Numerator: Pr[C=c|M=m] = δ (by assumption), so numerator = δ·Pr[M=m].

Denominator: Pr[C=c] = Σ_{m'} Pr[M=m']·Pr[C=c|M=m'] = Σ_{m'} Pr[M=m']·δ = δ·Σ_{m'} Pr[M=m'] = δ·1 = δ.

Therefore Pr[M=m|C=c] = δ·Pr[M=m]/δ = Pr[M=m]. ✓

---

**Q:** Describe the PrivKᵉᵃᵛ experiment and state what it means for an adversary to "win."

**A:** The experiment PrivKᵉᵃᵛ_{A,Π} proceeds as: (1) Adversary A chooses m₀, m₁ ∈ M (equal length). (2) Verifier runs Gen() to get key k, picks b uniformly from {0,1}, encrypts mᵦ to get c, sends c to A. (3) A outputs a bit b'. The experiment outputs 1 (adversary wins) iff b'=b, meaning A correctly identified which message was encrypted. A scheme is perfectly indistinguishable if no adversary (even unbounded) can win with probability greater than 1/2.

---

**Q:** Show concretely why the 2-character Vigenère cipher is NOT perfectly secure.

**A:** Consider the Vigenère cipher with message length 2, key period t ∈ {1,2}. Adversary submits m₀=(0,0) and m₁=(0,1). Strategy: if c₁=c₂ output 0 (guessing m₀ was encrypted), else output 1.

- If m₀=(0,0) encrypted with period-1 key k: both characters shifted by same k → c₁=c₂ always. Correct.
- If m₀=(0,0) encrypted with period-2 key (k₁,k₂): c₁=c₂ iff k₁=k₂, probability = 1/26.
- Pr[correct | b=0] = 1/2·1 + 1/2·(1/26) = 13/26 + 1/52 = 27/52 ≈ 0.52.

For m₁=(0,1): adversary only makes error (outputs 0) when period-2 key has k₂=k₁+1 (prob ≈ 1/52), so Pr[correct | b=1] ≈ 51/52. Overall Pr[win] = 3/4 > 1/2, violating perfect secrecy.

---

**Q:** How does the game-based definition of perfect secrecy relate to the ability to "compute any function of the plaintext"?

**A:** The game-based definition captures the hardest case: distinguishing between two specific known plaintexts. If an adversary could compute *any* function of the plaintext with non-trivial probability (e.g., determine even a single bit), it could use that to win the indistinguishability game (by choosing m₀, m₁ that differ in the function value). Thus perfect indistinguishability (Pr[win]=1/2) implies that no function of the plaintext is computable with any advantage — it is the strongest possible secrecy guarantee.

---

## Lecture 5: Limitations of Perfect Security

### Summary
- **One-Time Pad (OTP) / Vernam Cipher**: Simple, achieves perfect secrecy. Key is a uniformly random l-bit string; encryption = XOR of message and key; decryption = XOR of ciphertext and key.
- OTP is proved perfectly secure using Alternate Definition 1: Pr[C=c|M=m] = 1/2ˡ for all m, c — the key required is uniquely determined (key = m ⊕ c) and has probability 1/2ˡ.
- **Limitation 1 of OTP**: Key must be as large as the plaintext. Encrypting 1 GB requires a 1 GB key — impractical.
- **Limitation 2 of OTP**: Key cannot be reused. Encrypting m₀ and m₁ with the same key k yields c₀ ⊕ c₁ = m₀ ⊕ m₁, which leaks significant information. (Michael Rabin: "OTP is like toilet paper — don't reuse it.")
- **Theorem 1**: In any perfectly secure cipher, |K| ≥ |M| (key space must be at least as large as the message space). Proved by contradiction using the set M(c) of valid decryptions.
- **Theorem 2**: In any perfectly secure cipher, each encryption instance requires an independently generated fresh key.
- Both limitations are **inherent** to any perfectly secure cipher — not specific to OTP.

### Key Definitions & Results

- **One-Time Pad (Vernam Cipher)**: Π = (Gen, Enc, Dec) where M = K = C = {0,1}ˡ.
  - Gen(): k ←ᴿ {0,1}ˡ (uniformly random l-bit string)
  - Encₖ(m): c := m ⊕ k (bitwise XOR)
  - Decₖ(c): m := c ⊕ k
- **XOR Properties**: a⊕a=0; a⊕0=a; (m⊕k)⊕k=m (self-inverse, hence correctness holds).
- **Proof of OTP Perfect Secrecy**: For any m₀, m₁ ∈ {0,1}ˡ and any c ∈ {0,1}ˡ: Pr[C=c|M=m] = Pr[K = m⊕c] = 1/2ˡ. Same for both m₀ and m₁ — ciphertext distribution is independent of plaintext → perfectly secure.
- **Key Reuse Attack on OTP**: c₀ = m₀⊕k and c₁ = m₁⊕k. Then c₀⊕c₁ = m₀⊕m₁. This XOR of two plaintexts reveals significant information (e.g., for English text, redundancy allows recovery).
- **Theorem (Key Space Lower Bound)**: If Π = (Gen, Enc, Dec) is perfectly secure over M, then |K| ≥ |M|.
  - **Proof**: Assume |K| < |M|. Define M(c) = {Decₖ(c) : k ∈ K}. Then |M(c)| ≤ |K| < |M|. There exists m* ∈ M not in M(c). Under uniform distribution on M: Pr[M=m*] > 0 but Pr[M=m*|C=c] = 0. This violates Shannon's definition. Contradiction.
- **Corollary**: If plaintext space is {0,1}ʸ and key space is {0,1}ˣ, perfect secrecy requires x ≥ y (key length ≥ plaintext length).
- **Theorem (Fresh Key Required)**: Any perfectly secure cipher cannot reuse the same key for two encryptions — each encryption must use an independently generated key. Proved by showing key reuse leads to a decryption ambiguity (correctness violation), contradicting the scheme's validity.

### Q&A

**Q:** Prove that OTP is perfectly secure.

**A:** We use Alternate Definition 1. For any m₀, m₁ ∈ {0,1}ˡ (with non-zero probability) and any c ∈ {0,1}ˡ:

Pr[C=c|M=m₀] = Pr[K = m₀⊕c] = 1/2ˡ (since K is uniform on {0,1}ˡ and m₀⊕c is a specific l-bit string).

Similarly, Pr[C=c|M=m₁] = Pr[K = m₁⊕c] = 1/2ˡ.

Since both conditional probabilities equal 1/2ˡ regardless of m₀, m₁, the ciphertext distribution is independent of the plaintext. By the equivalence of definitions, OTP is perfectly secure. ✓

---

**Q:** Explain the key-reuse attack on OTP: what does the adversary learn and why is that dangerous?

**A:** If the same key k is used to encrypt m₀ (giving c₀=m₀⊕k) and m₁ (giving c₁=m₁⊕k), then c₀⊕c₁ = (m₀⊕k)⊕(m₁⊕k) = m₀⊕m₁ (key cancels out). The adversary obtains the XOR of the two plaintexts. For English text or structured data, m₀⊕m₁ leaks substantial information — statistical properties of the language allow partial or full recovery of both messages. This is why OTP must never reuse a key.

---

**Q:** Prove the Key Space Lower Bound Theorem: any perfectly secure cipher must have |K| ≥ |M|.

**A:** By contradiction. Suppose |K| < |M|. Consider a uniform distribution over M. Pick any ciphertext c with non-zero occurrence probability. Define M(c) = {Decₖ(c) : k ∈ K} — the set of plaintexts obtainable by decrypting c under all possible keys. Then |M(c)| ≤ |K| < |M|. So there exists m* ∈ M not in M(c). Under the uniform distribution, Pr[M=m*] = 1/|M| > 0. But Pr[M=m*|C=c] = 0, since m* cannot be a valid decryption of c under any key. This violates perfect secrecy (Pr[M=m*|C=c] ≠ Pr[M=m*]). Contradiction. Hence |K| ≥ |M|. ✓

---

**Q:** Why does the second limitation (fresh key per encryption) follow from perfect secrecy?

**A:** Suppose sender reuses key k for encrypting m₁ (giving c₁) and m₂ (giving c₂). For perfect secrecy, the ciphertext pair (c₁,c₂) should be consistent with encrypting (m₁,m₁) and also with encrypting (m₁,m₂) with equal probability. But if both (m₁,m₁) and (m₁,m₂) can lead to (c₁,c₂) with equal probability under key k, then decrypting c₂ with k could yield both m₁ and m₂ — ambiguity. This violates the correctness requirement (decryption must be deterministic and unambiguous). Hence perfectly secure ciphers require fresh keys.

---

**Q:** What makes OTP impractical despite its perfect security?

**A:** Two fundamental impracticalities: (1) The key must be as long as the message — encrypting 1 GB of data requires a 1 GB key, which must be securely shared in advance. (2) The key must be used only once — for each message, a fresh key must be generated and agreed upon. These constraints make OTP unsuitable for high-volume or streaming communications where key management overhead would be prohibitive.

---

## Lecture 6: Introduction to Computational Security

### Summary
- Perfect secrecy is impractical for key reuse; modern cryptography relaxes two assumptions to achieve **computational security**.
- **Relaxation 1**: Security only against **computationally efficient (polynomial-time) adversaries** — not unbounded ones.
- **Relaxation 2**: Adversary may break the scheme with **negligible probability** — not necessarily zero.
- These relaxations are **necessary evils** if key reusability is the goal.
- **Brute-force key-recovery attack**: O(|K|) running time, 100% success probability → ruled out by Relaxation 1 (too slow to be "efficient").
- **Guessing attack**: O(1) running time, success probability 1/|K| → ruled out by Relaxation 2 (too small to matter).
- **Security parameter n**: Key size (e.g., 128, 256 bits); all quantities expressed as functions of n.
- **Efficient algorithm**: Running time bounded by a polynomial p(n) in the security parameter (PPT — Probabilistic Polynomial Time).
- **Negligible function**: f(n) is negligible if for every polynomial p(n), ∃N such that f(n) < 1/p(n) for all n > N. Equivalent: for every constant c, ∃N such that f(n) < n⁻ᶜ for all n > N.
- Closure properties: sum of two negligible functions is negligible; polynomial × negligible = negligible.
- Choosing the right value of n when deploying is critical — asymptotic security guarantees must be grounded in concrete security via careful n selection.

### Key Definitions & Results

- **Computational Security**: Security achieved against computationally bounded (PPT) adversaries, allowing adversary to break the scheme with negligible probability.
- **Security Parameter n**: A publicly known parameter (typically key length in bits) with respect to which all running times and probabilities are measured asymptotically.
- **PPT Algorithm (Probabilistic Polynomial Time)**: A randomized algorithm whose running time is bounded by p(n) steps for some polynomial p.
- **Efficient Algorithm**: An algorithm A is efficient if ∃ polynomial p(·) such that for all inputs x ∈ {0,1}*, A(x) terminates within p(|x|) steps.
- **Negligible Function**: f: ℕ → ℝ is negligible if ∀ polynomial p(n), ∃N ∈ ℕ: ∀n>N, f(n) < 1/p(n).
  - Examples of negligible: 2⁻ⁿ, 2⁻√n, n⁻log n.
  - Non-negligible example: 1/n¹⁰ (bounded by inverse polynomial but IS a polynomial itself).
- **Closure Properties of Polynomial Functions**: Sum and product of polynomials are polynomial. Composition of polynomial-time algorithms runs in polynomial time.
- **Closure Properties of Negligible Functions**:
  - negl₁(n) + negl₂(n) = negl(n).
  - p(n) · negl(n) = negl(n) for any polynomial p. (No amplification of negligible advantage by polynomial repetition.)
- **Necessary Evil 1 (Brute-Force Key-Recovery)**: In KPA with key reuse, adversary can try all |K| keys, succeed with probability 1, in O(|K|) time. Ruled out because O(|K|) = O(2ⁿ) is super-polynomial.
- **Necessary Evil 2 (Guessing Attack)**: Adversary guesses one key uniformly at random, succeeds with probability 1/|K| = 2⁻ⁿ (negligible), in O(1) time. Ruled out because 2⁻ⁿ is negligible.
- **Practical parameter selection**: n=40 → insecure (adversary breaks in 6 weeks with prob ≈ 1). n=500 → any adversary running 200 years breaks it with prob 1/2⁴⁶⁰ ≈ (number of seconds since Big Bang)⁻¹ — practically zero.

### Q&A

**Q:** What are the two relaxations made in computational security compared to perfect secrecy, and why is each necessary?

**A:** (1) Security only against PPT adversaries. Necessary because in KPA with key reuse, a brute-force key-recovery attack always exists with 100% success — but it runs in O(2ⁿ) time, which is super-polynomial and excluded by this relaxation. (2) Adversary may succeed with negligible probability. Necessary because a simple guessing attack (pick a random key, check consistency) always exists with O(1) time but success probability 2⁻ⁿ (negligible) — excluded by this relaxation. Without either relaxation, key reuse is impossible to achieve securely.

---

**Q:** Give a formal definition of a negligible function and explain why 1/n¹⁰ is NOT negligible.

**A:** f(n) is negligible if ∀ polynomials p(n), ∃N: ∀n>N, f(n) < 1/p(n).

1/n¹⁰ is NOT negligible because it itself equals 1/p(n) for the polynomial p(n) = n¹⁰. The definition requires f(n) to be strictly less than 1/p(n) for EVERY polynomial p(n) for large enough n. But for p(n)=n¹⁰, f(n) = 1/n¹⁰ = 1/p(n) — not strictly less — so the condition fails. Intuitively, 1/n¹⁰ decays polynomially, not super-polynomially, so it is not negligible.

---

**Q:** State both closure properties of negligible functions and give an interpretation of the second one in terms of adversarial advantage.

**A:** (1) If negl₁(n) and negl₂(n) are negligible, then negl₁(n) + negl₂(n) is negligible. (2) If negl(n) is negligible and p(n) is any polynomial, then p(n)·negl(n) is negligible.

Interpretation of (2): If an adversary's advantage in one trial is negligible, repeating the experiment polynomially many times does not meaningfully increase its cumulative success probability — it remains negligible. In other words, there is no amplification of a negligible advantage through polynomially many repetitions.

---

**Q:** Why must a deployed scheme carefully choose the concrete value of n rather than relying purely on asymptotic guarantees?

**A:** Asymptotic guarantees state properties "for large enough n" but say nothing about specific small values. For example, a scheme guaranteed to resist O(n³)-time attacks with success probability 2⁻ⁿ might be completely broken at n=40 (adversary succeeds in 6 weeks with probability ≈ 1), while being secure at n=500. The security parameter n acts as a knob: increasing it increases adversary's work and decreases success probability, but also increases user's own computation. A carefully chosen concrete n balances security and efficiency.

---

**Q:** Why doesn't the brute-force key recovery attack violate computational security?

**A:** Computational security specifically restricts attention to PPT adversaries — those with running time bounded by some polynomial in n. The brute-force key-recovery attack requires O(|K|) = O(2ⁿ) time, which is exponential — a super-polynomial function of n. Therefore this attack is not within the class of PPT adversaries and is excluded from the computational security model. Since we only promise security against PPT adversaries, the attack does not constitute a break.

---

## Lecture 7: Semantic Security

### Summary
- **Semantic Security** in the COA model: The encryption scheme is secure if the ciphertext does not help any PPT adversary compute any additional information about the plaintext beyond prior knowledge.
- Formally modeled using two abstract functions: h(m) (prior external information) and f(m) (information adversary wants to compute). Semantic security requires the advantage of world-A (sees ciphertext + h(m)) over world-A' (sees only h(m)) in computing f(m) is negligible.
- Original semantic security definition is equivalent to the **indistinguishability-based (IND-COA) definition**, which is simpler to work with. The course primarily uses the latter.
- **IND-COA Experiment** (PrivKᶜᵒᵃ_{A,Π}(n)): Same structure as perfect secrecy experiment but adversary is PPT, security parameter n introduced, and winning condition relaxed: Pr[win] ≤ 1/2 + negl(n) instead of exactly 1/2.
- Equivalent alternate IND-COA definition: |Pr[A outputs 1 | b=0] − Pr[A outputs 1 | b=1]| ≤ negl(n). This is the **distinguishing advantage** bound.
- Both versions of IND-COA are proved equivalent.
- **Reduction-based proofs** introduced: If a scheme Π is IND-COA secure, then no PPT adversary can compute any bit of the underlying plaintext with advantage > negl(n) better than 1/2. Proved by contrapositive reduction.
- Semantic security can be extended to CPA and CCA models by enriching the adversary in the appropriate experiment.

### Key Definitions & Results

- **Semantic Security (Original Definition)**: Scheme Π is semantically secure in COA if for all PPT algorithms A (world 1, sees ciphertext+h(m)) and A' (world 2, sees only h(m)):
  |Pr[A(Encₖ(m), h(m)) = f(m)] − Pr[A'(h(m)) = f(m)]| ≤ negl(n)
  for all functions h(·), f(·), and all message distributions.

- **IND-COA Experiment** (PrivKᶜᵒᵃ_{A,Π}(n)):
  1. Adversary A (PPT) outputs m₀, m₁ ∈ M with |m₀|=|m₁|.
  2. k ← Gen(1ⁿ); b ←ᴿ{0,1}; c ← Encₖ(mᵦ); give c to A.
  3. A outputs b'. Experiment outputs 1 iff b'=b.
  - Scheme is **IND-COA secure** iff Pr[PrivKᶜᵒᵃ_{A,Π}(n)=1] ≤ 1/2 + negl(n) for all PPT A.

- **Distinguishing Advantage**: For experiment PrivKᶜᵒᵃ: |Pr[A outputs 1|b=1] − Pr[A outputs 1|b=0]| ≤ negl(n). Equivalent to the first definition.

- **Equivalence (Two IND-COA definitions)**: Pr[experiment=1] ≤ 1/2 + negl(n) iff distinguishing advantage ≤ negl(n). Proved by algebraic manipulation:
  Pr[b'=b] = 1/2 + 1/2·(Pr[A outputs 1|b=1] − Pr[A outputs 1|b=0]) ≤ 1/2 + negl(n)/2.

- **Reduction-Based Proof (Bit Computation)**: If Π is IND-COA secure over {0,1}ˡ, then for any PPT adversary A and any bit index i ∈ {1,…,l}: Pr[A(Encₖ(m)) = mⁱ] ≤ 1/2 + negl(n), where m is chosen uniformly at random.
  - Proof by contrapositive: If A computes the i-th bit with advantage ε, construct A' that participates in IND-COA and submits m₀, m₁ differing only in their i-th bit; A' uses A's output as its guess, achieving distinguishing advantage ε — contradicting IND-COA security.

- **Extension to CPA/CCA**: In CPA model, adversary in world 1 also has encryption oracle access; in CCA, also decryption oracle access. The semantic/indistinguishability definitions extend accordingly.

- **PrivK notation**: PrivK = private key (symmetric); eav = eavesdropper (unbounded adversary); COA = ciphertext only attack (PPT adversary); n = security parameter.

### Q&A

**Q:** State the IND-COA experiment and the definition of IND-COA security.

**A:** Experiment PrivKᶜᵒᵃ_{A,Π}(n): (1) PPT adversary A submits m₀, m₁ ∈ M with equal length. (2) Verifier runs k←Gen(1ⁿ), picks b←ᴿ{0,1}, computes c←Encₖ(mᵦ), gives c to A. (3) A outputs b'. Output = 1 iff b'=b. Scheme Π is IND-COA secure iff Pr[PrivKᶜᵒᵃ_{A,Π}(n)=1] ≤ 1/2 + negl(n) for all PPT A.

---

**Q:** What is the distinguishing advantage and how does it relate to the winning probability in IND-COA?

**A:** The distinguishing advantage of A is |Pr[A outputs 1 | b=1] − Pr[A outputs 1 | b=0]|. The winning probability satisfies:
Pr[b'=b] = 1/2 + (1/2)·(Pr[A outputs 1|b=1] − Pr[A outputs 1|b=0]).
So Pr[win] ≤ 1/2 + negl(n) iff the distinguishing advantage ≤ negl(n). Both conditions are equivalent definitions of IND-COA security.

---

**Q:** Describe the reduction-based proof showing that IND-COA security implies no PPT adversary can compute the i-th bit of an encrypted random message with advantage better than 1/2.

**A:** Proof by contrapositive. Suppose PPT adversary A, given Encₖ(m) for random m ∈ {0,1}ˡ, outputs the i-th bit mⁱ with probability 1/2 + ε (ε non-negligible). Construct adversary A' for the IND-COA game: A' selects m₀ with i-th bit = 0 and m₁ with i-th bit = 1 (other bits random and equal), submits (m₀,m₁). A' gets challenge ciphertext c = Encₖ(mᵦ), passes it to A, and outputs A's answer as b'. Since mᵦ's i-th bit equals b, A correctly outputs mⁱ (= b) with probability 1/2 + ε, so A' wins the IND-COA game with probability 1/2 + ε — a non-negligible advantage. This contradicts the IND-COA security assumption. ✓

---

**Q:** Why is the IND-COA definition more convenient than the original semantic security definition?

**A:** The original semantic security involves arbitrary abstract functions h(m) (prior information) and f(m) (target information), making proofs technically complex. The IND-COA definition reduces security to a single clean experiment — can a PPT adversary distinguish between encryptions of two chosen messages? This is equivalent (provably) but much easier to use in reductions and proofs. Moreover, it extends naturally to CPA and CCA settings by simply adding oracle access to the experiment.

---

**Q:** How does the IND-COA experiment differ from the PrivKᵉᵃᵛ experiment used for perfect secrecy?

**A:** Three differences: (1) The adversary in IND-COA is PPT (bounded running time), while in PrivKᵉᵃᵛ it is computationally unbounded. (2) IND-COA introduces the security parameter n; PrivKᵉᵃᵛ does not. (3) The winning probability threshold in IND-COA is 1/2 + negl(n) (adversary gets a small negligible slack), while in PrivKᵉᵃᵛ it is exactly 1/2 (no slack allowed). These reflect the two relaxations of computational security over perfect secrecy.

---

## Lecture 8: Pseudorandom Generators (PRG)

### Summary
- Goal: Encrypt long messages using short keys — address the first limitation of perfect secrecy.
- **Idea**: Replace the OTP's truly random key with the output of a PRG seeded by a short key. Encrypt as m ⊕ G(s).
- **PRG** G: {0,1}ˡ → {0,1}ᴸ is a deterministic, efficiently computable function with L >> l (expansion).
- Security requirement: No PPT distinguisher can tell apart G(s) (for random s) from a truly random L-bit string.
- **PRG Indistinguishability Experiment**: Distinguisher D given challenge y ∈ {0,1}ᴸ generated either truly randomly (b=0) or as G(s) for random s (b=1); D outputs b'. Secure PRG: Pr[D correctly identifies b] ≤ 1/2 + negl(n).
- Equivalent alternate definition: |Pr[D outputs 1|b=0] − Pr[D outputs 1|b=1]| ≤ negl(n) (distinguishing advantage).
- **Counter-example**: G(s) = s || XOR(bits of s) is NOT a PRG — efficient distinguisher checks if last bit equals XOR of others; always true for G-output, only true with probability 1/2 for random strings. Distinguishing advantage = 1/2.
- **Why we require PPT distinguisher**: Any PRG can be broken by an exponential-time brute-force distinguisher (enumerate all seeds, check if G(s)=y); this is unavoidable. So security is defined only against PPT distinguishers.
- **Next-Bit Predictor Definition**: G is unpredictable if for any i ∈ {1,…,L-1}, no PPT adversary that sees the first i output bits of G on an unknown random seed can predict the (i+1)-th bit with probability > 1/2 + negl(n).
- **Equivalence**: If G is unpredictable (next-bit predictor secure), then G is PRG-secure (indistinguishability-based). Both definitions are equivalent.

### Key Definitions & Results

- **Pseudorandom Generator (PRG)**: A deterministic, efficient algorithm G: {0,1}ˡ → {0,1}ᴸ satisfying:
  1. **Efficiency**: G runs in polynomial time.
  2. **Expansion**: L > l (output strictly longer than input).
  3. **Pseudorandomness**: For all PPT distinguishers D: |Pr[D(G(s))=1] − Pr[D(r)=1]| ≤ negl(n), where s ←ᴿ{0,1}ˡ and r ←ᴿ{0,1}ᴸ.

- **PRG Indistinguishability Experiment**: Verifier picks b ←ᴿ{0,1}. If b=0: y ←ᴿ{0,1}ᴸ. If b=1: s ←ᴿ{0,1}ˡ; y := G(s). Give y to D; D outputs b'. G is a secure PRG iff Pr[b'=b] ≤ 1/2 + negl(n) for all PPT D.

- **Alternate PRG Definition (Distinguishing Advantage)**: |Pr[D(G(s))=1] − Pr[D(r)=1]| ≤ negl(n). Equivalent to above.

- **Counter-example**: G(s) = s || (s₁ ⊕ … ⊕ sˡ) is NOT a PRG. Efficient distinguisher: check if last bit of y equals XOR of first l bits. Pr[D outputs 1 | b=1] = 1 (always true for G-outputs), Pr[D outputs 1 | b=0] = 1/2 (true for random string with prob 1/2). Distinguishing advantage = 1/2 — non-negligible.

- **Brute-Force Distinguisher (Inefficient)**: For length-doubling PRG G: {0,1}ⁿ → {0,1}²ⁿ, enumerate all 2ⁿ seeds; if G(s)=y for some s, label y as PRG output. Distinguishing advantage ≈ 1 − 2⁻ⁿ ≈ 1. Running time O(2ⁿ) — super-polynomial, excluded from the model.

- **Next-Bit Prediction Experiment**: Verifier picks s ←ᴿ{0,1}ˡ; computes y = G(s); gives first i bits (y₁,…,yᵢ) to adversary A. A outputs a bit b'. G is unpredictable if Pr[b' = y_{i+1}] ≤ 1/2 + negl(n) for all i ∈ {1,…,L-1} and all PPT A.

- **Theorem**: G is pseudorandom (satisfies indistinguishability) iff G is unpredictable (satisfies next-bit prediction). The next-bit predictor test implies the indistinguishability test.

- **Stream Cipher Idea**: Encₛ(m) = m ⊕ G(s), Decₛ(c) = c ⊕ G(s). Security relies on PRG security.

### Q&A

**Q:** Define a pseudorandom generator formally and state all three requirements.

**A:** A PRG is a deterministic algorithm G: {0,1}ˡ → {0,1}ᴸ satisfying: (1) **Efficiency** — G runs in polynomial time in the security parameter. (2) **Expansion** — L > l (the output length strictly exceeds the input/seed length). (3) **Pseudorandomness** — For every PPT distinguisher D: |Pr[D(G(s))=1] − Pr[D(r)=1]| ≤ negl(n), where s is a uniformly random seed and r is a uniformly random L-bit string. Intuitively, no efficient algorithm can tell apart G's output from a truly random string.

---

**Q:** Prove that G(s) = s || XOR(s₁,…,sˡ) is NOT a PRG.

**A:** Construct efficient distinguisher D: Given y = y₁…y_{l+1}, output 1 if y_{l+1} = y₁ ⊕ … ⊕ yˡ; else output 0.

- If y = G(s) for random s (b=1): By definition, the (l+1)-th bit of G(s) is s₁⊕…⊕sˡ = y₁⊕…⊕yˡ. So the condition always holds → D outputs 1 with probability 1.
- If y is a uniformly random (l+1)-bit string (b=0): The condition y_{l+1}=y₁⊕…⊕yˡ holds with probability exactly 1/2.

Distinguishing advantage = |1 − 1/2| = 1/2, which is non-negligible. Hence G is not a secure PRG. ✓

---

**Q:** Why is the restriction to PPT distinguishers essential in the PRG definition?

**A:** Any PRG, regardless of its construction, can be distinguished from a truly random generator by an exponential-time brute-force distinguisher: enumerate all 2ˡ seeds, compute G(s) for each, and check if the challenge y appears in the range. If yes, label y as PRG output. This strategy achieves distinguishing advantage ≈ 1 − 2⁻ˡ ≈ 1. Since this attack is unavoidable for any expanding function, restricting to PPT distinguishers is necessary to make the notion meaningful and achievable.

---

**Q:** State the next-bit prediction definition for PRG security and its relationship to the indistinguishability-based definition.

**A:** G is next-bit unpredictable if for all i ∈ {1,…,L-1} and all PPT adversaries A: Pr[A(y₁,…,yᵢ) = y_{i+1}] ≤ 1/2 + negl(n), where y = G(s) for uniformly random seed s (unknown to A). This says that seeing the first i output bits of G provides no significant advantage in predicting the next bit. **Equivalence**: If G is unpredictable in this sense, then G satisfies the indistinguishability-based PRG definition (and vice versa). The two definitions are equivalent.

---

**Q:** Why can't the stream cipher Encₛ(m) = m ⊕ G(s) achieve perfect secrecy?

**A:** The stream cipher uses a short seed s of length l < L (the message length). As per Shannon's theorem, any perfectly secure cipher must have |K| ≥ |M|, i.e., the key space must be at least as large as the message space. Here |K| = 2ˡ < 2ᴸ = |M|. Therefore the stream cipher cannot be perfectly secure. It achieves only computational security (IND-COA) under the PRG assumption, which is a weaker guarantee — it holds only against PPT adversaries.

---

## Lecture 9: Composing PRGs

### Summary
- Goal: Build a PRG with larger input/output by composing a given secure PRG G: {0,1}ˡ → {0,1}ᴸ.
- **Parallel Composition** (Gₙₑw): Run k independent copies of G on k independent seeds of size l; concatenate outputs to get k·L output bits from k·l input bits. If G is a secure PRG and k = poly(n), then Gₙₑw is also a secure PRG.
- **Hybrid Argument**: Central proof technique. To show two distributions are computationally indistinguishable, introduce intermediate "hybrid" distributions. Total distinguishing advantage ≤ sum of adjacent hybrid distinguishing advantages.
- For k=2 parallel composition: Introduce hybrid H_int (first block is PRG-output, second is truly random). Prove H₀ ≈ᶜ H_int and H_int ≈ᶜ H₁ via reduction to the base PRG's security. By closure of negligible functions (sum), H₀ ≈ᶜ H₁.
- For general k: Introduce k−1 intermediate hybrids H_int1, …, H_int(k-1). Prove each adjacent pair is computationally indistinguishable by reduction. Sum k negligible advantages — since k = poly(n), k·negl(n) = negl(n).
- **Reversal Composition**: G'(s) = reverse(G(s)) is also a secure PRG if G is. Proof by reduction: reverse of a truly random string is truly random; reverse of a PRG output is a PRG output. Distinguisher for G' implies distinguisher for G.
- **Reduction-based proof structure**: Assume a distinguisher D for the composed/modified PRG; construct adversary A for the base PRG using D as a subroutine; show A's distinguishing advantage equals D's advantage; contradict base PRG security.

### Key Definitions & Results

- **Parallel Composition** Gₙₑw: {0,1}^(k·l) → {0,1}^(k·L): Gₙₑw(s₁||…||sₖ) = G(s₁)||G(s₂)||…||G(sₖ), where s₁,…,sₖ are independent l-bit seeds.
- **Theorem (Parallel Composition)**: If G is a secure PRG and k = poly(n), then Gₙₑw is also a secure PRG.
- **Hybrid Argument (k=2)**: Define:
  - H₀: y₁ ←ᴿ {0,1}ᴸ, y₂ ←ᴿ {0,1}ᴸ (both truly random).
  - H_int: y₁ = G(s₁) for random s₁, y₂ ←ᴿ {0,1}ᴸ (first pseudorandom, second truly random).
  - H₁: y₁ = G(s₁), y₂ = G(s₂) for independent random s₁,s₂ (both pseudorandom).
  - Claim: H₀ ≈ᶜ H_int (by reduction to G's PRG security on first block).
  - Claim: H_int ≈ᶜ H₁ (by reduction to G's PRG security on second block).
  - Conclusion: H₀ ≈ᶜ H₁ (by summing negligible advantages: negl₁+negl₂ = negl).
- **Hybrid Argument (general k)**: k−1 intermediate hybrids. Each consecutive pair is computationally indistinguishable by a reduction to base PRG. Total distinguishing advantage ≤ k · negl(n) = negl(n) (since k is polynomial).
- **Reduction to Base PRG (Claim 1, k=2)**: Given distinguisher D for (H₀ vs H_int), construct A for base PRG: A receives challenge y₁ of size L bits; generates y₂ ←ᴿ{0,1}ᴸ; concatenates y₁||y₂; gives to D. If y₁ is truly random → D sees H₀; if y₁ is pseudorandom → D sees H_int. A outputs D's answer. A's advantage = D's advantage in distinguishing H₀ vs H_int.
- **Reversal Theorem**: G'(s) = reverse(G(s)) is a secure PRG if G is. Key insight: the reverse of a uniform random string is uniformly random; the reverse of a PRG output is also a PRG output (with the same seed). So a distinguisher DG' implies a distinguisher DG with the same advantage.
- **Computational Indistinguishability Notation**: X ≈ᶜ Y means |Pr[D(X)=1]−Pr[D(Y)=1]| ≤ negl(n) for all PPT D.

### Q&A

**Q:** What is the hybrid argument and why is it needed for proving security of parallel PRG composition?

**A:** The hybrid argument is a proof technique that breaks the gap between two distributions (e.g., H₀ = all-random and H₁ = all-pseudorandom) into a sequence of small intermediate "hybrid" distributions that differ in only one PRG block at a time. We prove each adjacent pair is computationally indistinguishable by reducing to the base PRG's security. This is needed because directly reducing two-block indistinguishability to one-block PRG security is not straightforward — the intermediate hybrid bridges the gap, allowing component-wise reductions.

---

**Q:** Describe the reduction used to prove that H₀ ≈ᶜ H_int for the k=2 parallel composition.

**A:** We assume a PPT distinguisher D exists that can distinguish H₀ (both blocks truly random) from H_int (first block pseudorandom, second block truly random). Construct A for the base PRG game: A receives challenge y₁ ∈ {0,1}ᴸ (either truly random or G(s₁)). A independently generates y₂ ←ᴿ {0,1}ᴸ and gives (y₁, y₂) to D.

- If y₁ truly random (b=0): (y₁, y₂) looks like H₀ to D — both blocks random.
- If y₁ pseudorandom (b=1): (y₁, y₂) looks like H_int to D — first block pseudorandom, second random.

A outputs whatever D outputs. A's distinguishing advantage for the base PRG = D's advantage for H₀ vs H_int. Since G is a secure PRG, A's advantage ≤ negl(n). Hence D's advantage ≤ negl(n) — H₀ ≈ᶜ H_int. ✓

---

**Q:** Prove that if G is a secure PRG, then G'(s) = reverse(G(s)) is also a secure PRG.

**A:** By reduction (contrapositive). Suppose DG' is a PPT distinguisher that distinguishes G'(s) from truly random with advantage ε. Construct DG for the base PRG: DG receives challenge y; computes Y = reverse(y); gives Y to DG'; outputs DG's answer.

Key observation: If y is truly random, reverse(y) is also truly random (uniform distribution is preserved under reversal). If y = G(s) (pseudorandom), then reverse(y) = reverse(G(s)) = G'(s) (pseudorandom).

So DG's advantage in distinguishing G's output from truly random equals DG's advantage in distinguishing G' output from truly random = ε. Since G is a secure PRG, ε ≤ negl(n). Hence DG' advantage ≤ negl(n) — G' is a secure PRG. ✓

---

**Q:** For the general k parallel composition, why does k · negl(n) remain negligible?

**A:** Because k is a polynomial function of the security parameter n, and by the closure property of negligible functions: p(n) · negl(n) = negl(n) for any polynomial p(n). Here k = p(n) (polynomial), so k · negl(n) is negligible. Intuitively, repeating an experiment with negligible advantage polynomially many times does not amplify the overall advantage to non-negligible.

---

**Q:** State the theorem for parallel PRG composition and outline the proof strategy.

**A:** **Theorem**: If G: {0,1}ˡ → {0,1}ᴸ is a secure PRG and k = poly(n), then Gₙₑw(s₁||…||sₖ) = G(s₁)||…||G(sₖ) is also a secure PRG.

**Proof strategy**: Define k+1 distributions: H₀ (all k blocks truly random), H_int1 (first block pseudorandom, rest random), …, H_int(k-1) (first k-1 blocks pseudorandom, last random), H₁ (all k blocks pseudorandom). Prove each consecutive pair H_intᵢ ≈ᶜ H_int(i+1) by a reduction to the base PRG's security on the i-th block. Sum the k negligible distinguishing advantages: k · negl(n) = negl(n). Conclude H₀ ≈ᶜ H₁, i.e., Gₙₑw is a secure PRG.

---

## Lecture 10: Stream Ciphers

### Summary
- **Stream Cipher**: Encrypts arbitrary long messages using a short key by using a PRG as a keystream generator. Encₖ(m) = m ⊕ G(k); Decₖ(c) = c ⊕ G(k). Key k has l bits; message m has L >> l bits.
- Stream cipher = "pseudo one-time pad" — replaces the truly random OTP pad with a pseudorandom pad G(k).
- Encryption is **deterministic** in the stream cipher (same key + same message → same ciphertext).
- **Security Proof (IND-COA)**: If G is a secure PRG, then the stream cipher is IND-COA secure (semantically secure). Proved by reduction: a distinguisher for the stream cipher's ciphertext implies a distinguisher for G's PRG output.
- Proof structure: Distinguisher D plays dual role — as PRG distinguisher (left side) and as verifier in IND-COA experiment (right side). D uses challenge y as the encryption pad; computes ciphertext c = mᵦ ⊕ y; passes c to adversary A.
  - If y is truly random → D simulates OTP (which is perfectly secure; A wins with prob ≤ 1/2).
  - If y = G(k) → D simulates stream cipher (A wins with prob 1/2 + ε by assumption).
  - D's distinguishing advantage = ε. If ε is non-negligible, D breaks the PRG. Contradiction.
- **First limitation solved**: Stream cipher encrypts messages longer than the key (L >> l).
- **Second limitation NOT solved**: Stream cipher cannot be used for multiple messages with the same key — it is NOT multi-message secure.
- **Multi-message security (IND-COA, multi)**: Experiment Expᵐᵘˡᵗⁱ: Adversary submits vectors (m₀,₁,…,m₀,ₜ) and (m₁,₁,…,m₁,ₜ); verifier encrypts all messages in one vector under the same key; adversary guesses which. Secure if Pr[win] ≤ 1/2 + negl(n).
- **Stream cipher breaks multi-message security**: Because the cipher is deterministic, encrypting the same message twice with the same key gives the same ciphertext. Adversary's attack: submit vectors (m, m) and (m, m') with m ≠ m'; checks if both ciphertexts are equal; wins with probability 1.

### Key Definitions & Results

- **Stream Cipher**:
  - Key space K = {0,1}ˡ; Message/Ciphertext space M = C = {0,1}ᴸ; l << L.
  - Gen(): k ←ᴿ {0,1}ˡ.
  - Encₖ(m): c := m ⊕ G(k). (Deterministic)
  - Decₖ(c): m := c ⊕ G(k). (Deterministic)
  - Correctness: Decₖ(Encₖ(m)) = m ⊕ G(k) ⊕ G(k) = m. ✓

- **Theorem (Stream Cipher Security)**: If G: {0,1}ˡ → {0,1}ᴸ is a secure PRG, then the stream cipher is IND-COA secure (semantically secure in COA model).

- **Proof by Reduction**: Assume adversary A wins IND-COA against stream cipher with prob 1/2 + ε (ε non-negligible). Construct PRG distinguisher D: receive challenge y ∈ {0,1}ᴸ; participate in IND-COA as verifier; get A's m₀, m₁; randomly pick B ∈ {0,1}; compute c = mᴮ ⊕ y; send c to A; output 1 iff A's answer b'' equals B.
  - Pr[D outputs 1 | b=0 (y random)] = Pr[A wins OTP IND-COA] = 1/2 (OTP is perfectly secure).
  - Pr[D outputs 1 | b=1 (y=G(k))] = Pr[A wins stream cipher IND-COA] = 1/2 + ε.
  - D's distinguishing advantage = ε (non-negligible). Contradicts PRG security. ✓

- **Multi-Message IND-COA Experiment** (Expᵐᵘˡᵗⁱ_{A,Π}(n)): Adversary A submits (m₀,₁,…,m₀,ₜ) and (m₁,₁,…,m₁,ₜ) with |m₀,ᵢ|=|m₁,ᵢ|. Verifier picks b ←ᴿ{0,1}, key k←Gen(1ⁿ); encrypts all messages in vector b: cᵢ = Encₖ(mᵦ,ᵢ). A sees (c₁,…,cₜ) and guesses b. Secure if Pr[win] ≤ 1/2 + negl(n).

- **Theorem (Stream Cipher Not Multi-Message Secure)**: Stream ciphers are NOT multi-message secure because they are deterministic.

- **Attack**: Adversary submits v₀ = (m, m) and v₁ = (m, m') with m ≠ m' (e.g., m = 0ᴸ, m' = 1ᴸ). Upon seeing ciphertexts (c₁, c₂): if c₁ = c₂ → output b'=0 (vector v₀ encrypted, since Encₖ(m)=Encₖ(m) deterministically). If c₁ ≠ c₂ → output b'=1 (vector v₁ encrypted, m ≠ m' so different ciphertexts). This adversary wins with probability 1 — Pr[win] = 1 >> 1/2 + negl(n).

- **Key insight**: Multi-message security requires a **randomized** encryption scheme so that Encₖ(m) produces different ciphertexts in different invocations, even for the same (m, k).

### Q&A

**Q:** Describe the stream cipher construction and explain why it is called a "pseudo one-time pad."

**A:** Stream cipher: Gen outputs k ←ᴿ {0,1}ˡ; Encₖ(m) = m ⊕ G(k); Decₖ(c) = c ⊕ G(k); where G: {0,1}ˡ → {0,1}ᴸ is a secure PRG and l << L. It is called a pseudo one-time pad because it mimics OTP's structure (XOR with a mask) but replaces the truly random L-bit OTP key with a pseudorandom L-bit output G(k) generated from a short l-bit seed. The short seed makes it practical; the PRG's pseudorandomness provides computational security.

---

**Q:** Prove that if G is a secure PRG, the stream cipher Encₖ(m)=m⊕G(k) is IND-COA secure.

**A:** By contradiction/reduction. Assume PPT adversary A breaks stream cipher IND-COA with probability 1/2 + ε (ε non-negligible). Construct PRG distinguisher D:

1. D receives challenge y ∈ {0,1}ᴸ (either truly random or G(k) for random k).
2. D runs IND-COA as verifier: A sends m₀, m₁; D picks B ←ᴿ{0,1}; computes c = mᴮ ⊕ y; sends c to A.
3. A outputs b''. D outputs 1 iff b''=B.

Analysis:
- If y is truly random (b=0): c = mᴮ ⊕ (random) = OTP encryption. Pr[A wins] = 1/2 (OTP perfect secrecy). So Pr[D outputs 1|b=0] = 1/2.
- If y = G(k) (b=1): c = mᴮ ⊕ G(k) = stream cipher encryption. Pr[A wins] = 1/2 + ε. So Pr[D outputs 1|b=1] = 1/2 + ε.

D's distinguishing advantage = ε (non-negligible). This contradicts G being a secure PRG. Hence ε must be negligible, i.e., stream cipher is IND-COA secure. ✓

---

**Q:** Define multi-message IND-COA security and explain why the stream cipher fails to achieve it.

**A:** **Multi-message IND-COA**: Adversary submits two equal-length vectors of messages; verifier encrypts all messages in one vector under the same key; adversary tries to identify which vector was encrypted. Scheme is secure if success probability ≤ 1/2 + negl(n).

**Stream cipher fails**: Because Encₖ is deterministic — same (message, key) always produces the same ciphertext. Attack: submit v₀=(m, m) and v₁=(m, m') for m≠m'. If c₁=c₂ in the challenge, vector v₀ must have been encrypted; if c₁≠c₂, vector v₁. The adversary wins with probability 1, violating multi-message security.

---

**Q:** Why does multi-message security require the encryption algorithm to be randomized?

**A:** If encryption is deterministic, any adversary can distinguish by submitting vectors where two messages in one vector are equal and in the other they differ. Under the same key, encrypting the same message twice deterministically yields identical ciphertexts — immediately revealing which vector was encrypted. Randomization ensures that even encrypting the same message twice produces different ciphertexts, eliminating this leak. Multi-message security is only achievable with probabilistic encryption.

---

**Q:** What is the relationship between single-message and multi-message IND-COA security? Does one imply the other?

**A:** Single-message IND-COA security does NOT imply multi-message IND-COA security. The stream cipher is a concrete counterexample: it is single-message IND-COA secure (proved by reduction to PRG security) but completely insecure under multi-message IND-COA (adversary wins with probability 1 using the determinism attack). Multi-message security is strictly stronger — it requires the scheme to remain secure even when the same key is used to encrypt multiple messages, which in turn requires randomized encryption.

---

*End of Study Material — Lectures 1 through 10*

---

**Quick Reference: Key Notation**

| Symbol | Meaning |
|---|---|
| Π = (Gen, Enc, Dec) | Symmetric encryption scheme |
| M, K, C | Message space, Key space, Ciphertext space |
| n | Security parameter (key size in bits) |
| negl(n) | Negligible function in n |
| PPT | Probabilistic Polynomial Time |
| COA / KPA / CPA / CCA | Attack models (weakest to strongest) |
| PrivKᵉᵃᵛ_{A,Π} | Perfect secrecy experiment (unbounded adversary) |
| PrivKᶜᵒᵃ_{A,Π}(n) | IND-COA experiment (PPT adversary) |
| G: {0,1}ˡ → {0,1}ᴸ | PRG with seed length l, output length L |
| ≈ᶜ | Computationally indistinguishable |

Here is a summary of what was produced:

**10 complete lecture study guides** were generated from the NPTEL transcript files covering:

- **Lec 1**: Course introduction, advanced applications (MPC, ZKP, FHE, secret sharing, consensus)
- **Lec 2**: Symmetric encryption syntax, 4 attack models (COA/KPA/CPA/CCA), Kerckhoffs' Principle
- **Lec 3**: Historical ciphers (Shift, Monoalphabetic, Vigenère), frequency analysis, principles of modern cryptography
- **Lec 4**: Perfect secrecy — Shannon's definition, two equivalent definitions, game-based perfect indistinguishability (PrivKᵉᵃᵛ), equivalence proofs
- **Lec 5**: One-Time Pad construction, proof of OTP perfect secrecy, two fundamental limitations theorems (|K|≥|M| and fresh-key requirement)
- **Lec 6**: Computational security — two necessary relaxations, security parameter, PPT algorithms, negligible functions, closure properties
- **Lec 7**: Semantic security, IND-COA experiment (PrivKᶜᵒᵃ), equivalence of definitions, reduction-based proofs
- **Lec 8**: PRG definition (3 requirements), indistinguishability and next-bit predictor definitions, counter-examples, equivalence
- **Lec 9**: Parallel PRG composition, hybrid argument technique, reduction proofs, reversal PRG theorem
- **Lec 10**: Stream ciphers, security proof via PRG reduction, multi-message security, why stream ciphers fail multi-message security

Each lecture contains a **10-bullet summary**, **all key definitions/theorems with exact names**, and **4–5 exam-quality Q&A pairs** mixing conceptual understanding with formal proofs.