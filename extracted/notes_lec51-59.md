All 9 lectures have been read. Now I'll produce the comprehensive study material.

---

# Foundations of Cryptography — Study Material: Lectures 51–59
*Prof. Ashish Choudhury, IIIT Bangalore*

---

## Lecture 51: Digital Signatures

### Summary
- Digital signatures are the public-key analogue of physical signatures, providing authenticity and integrity in the asymmetric setting.
- A signature scheme is a triple (Gen, Sign, Vrfy): Gen outputs a signing key (sk) and a verification key (vk); Sign(sk, m) → σ; Vrfy(vk, m, σ) → {0,1}.
- **Correctness**: For every (vk, sk) output by Gen, and every message m, Vrfy(vk, m, Sign(sk, m)) = 1 except with negligible probability.
- **Security (Unforgeability)**: Defined via the experiment Sig-forge: adversary gets vk, can query a signing oracle polynomially many times, then must produce a forgery (m*, σ*) where m* was never queried. The scheme is secure if no PPT adversary wins with non-negligible probability.
- Signatures differ from MACs: Gen outputs two keys (public/private) rather than one shared key.
- Signatures are **publicly verifiable**, **transferable**, and provide **non-repudiation** — properties MACs lack.
- MACs are computationally cheaper; signatures involve expensive modular exponentiation.
- **Public Key Infrastructure (PKI)**: A Certificate Authority (CA) signs a certificate binding an entity's identity to their public key. Any verifier who trusts the CA's vk can verify the binding.
- **Hash-and-Sign Paradigm**: To sign arbitrary-length messages with a fixed-length signer, hash m with a collision-resistant hash H to get H(m) of length l, then sign H(m). Verification: recompute H(m) and verify the signature on it.
- **Security of Hash-and-Sign**: If the underlying fixed-length scheme is unforgeable AND H is collision resistant, the composed scheme is unforgeable. Proof by contradiction: a forgery either yields a hash collision or a direct forgery on the fixed-length scheme.
- **Signcryption**: Naive "encrypt-then-sign" in the public-key setting is insecure (a third party can strip the signature and re-sign the ciphertext under their own key). Authenticated encryption in the public-key setting requires a more sophisticated combination.

### Key Definitions & Results

- **Digital Signature Scheme**: Triple (Gen, Sign, Vrfy). Gen → (vk, sk); Sign(sk, m) → σ; Vrfy(vk, m, σ) → {0,1}.
- **Valid Signature**: σ is valid for m under vk if Vrfy(vk, m, σ) = 1.
- **Correctness**: Vrfy(vk, m, Sign(sk,m)) = 1 with all but negligible probability.
- **Sig-forge Experiment (Sig-forge_{A,Π}(n))**: Challenger runs Gen(1^n) → (vk, sk), gives vk to adversary A. A queries signing oracle (gets signatures on chosen messages). A outputs (m*, σ*). A wins iff m* was not queried AND Vrfy(vk, m*, σ*) = 1.
- **Unforgeable (Secure) Signature Scheme**: For all PPT A, Pr[Sig-forge_{A,Π}(n) = 1] ≤ negl(n).
- **PKI / Certificate**: A digital certificate is a signature by the CA on the statement "entity X has public key pk." Enables authentic key distribution under a minimal trust assumption.
- **Hash-and-Sign Paradigm**: Sig'(sk, m) = Sign(sk, H(m)); Vrfy'(vk, m, σ) = Vrfy(vk, H(m), σ). Requires collision-resistant H and unforgeable fixed-length Sign.
- **Non-repudiation**: Property arising from public verifiability — a signer cannot later deny producing a signature.
- **Transferability**: A valid (m, σ) pair can be shown to any third party who can independently verify it using vk.

### Q&A

**Q:** What are the two keys output by the key generation algorithm of a digital signature scheme, and who holds each?

**A:** Gen outputs the **signing key sk** (held privately by the signer) and the **verification key vk** (made publicly available). The signer uses sk to produce signatures; any verifier uses vk to check them.

---

**Q:** Describe the Sig-forge experiment and state the condition under which a signature scheme is called unforgeable.

**A:** In Sig-forge_{A,Π}(n): (1) Gen(1^n) → (vk, sk); vk is given to adversary A. (2) A may adaptively query a signing oracle, obtaining signatures σ_i on any chosen messages m_i. (3) A outputs a forgery candidate (m*, σ*). A wins iff (a) m* was not previously queried and (b) Vrfy(vk, m*, σ*) = 1. The scheme is **unforgeable** if for all PPT A, Pr[A wins] ≤ negl(n).

---

**Q:** Why does the "encrypt-then-authenticate" approach fail naively in the public-key setting, and what attack demonstrates this?

**A:** In the public-key setting, anyone can strip off a legitimate signer's signature and replace it with their own, since signing only requires the attacker's own signing key (no shared secret is involved). The **Charlie attack**: Alice encrypts her assignment m under Bob's public key to get ciphertext c, then signs c. Charlie intercepts, keeps c intact, re-signs c under his own signing key, and sends (c, σ_Charlie, "Charlie") to Bob. Bob decrypts c, getting Alice's work, but believes it came from Charlie. This cannot happen in the symmetric setting because the MAC key is shared only between the intended sender and receiver.

---

**Q:** State and prove (at a sketch level) the security of the hash-and-sign paradigm.

**A:** **Theorem**: If Π = (Gen, Sign, Vrfy) is an unforgeable fixed-length signature scheme and H is collision resistant, then Π' = (Gen, Sign', Vrfy') — where Sign'(sk,m)=Sign(sk,H(m)) — is unforgeable. **Proof sketch**: Suppose A forges (m*, σ*) against Π' with non-negligible probability. Case 1: Some queried m_i satisfies H(m_i)=H(m*) — then A has found a collision in H, contradicting collision resistance. Case 2: H(m*) ≠ H(m_i) for all queried m_i — then (H(m*), σ*) is a forgery on the underlying fixed-length scheme Π, contradicting its unforgeability. Both cases lead to contradiction, so no such A exists.

---

**Q:** List three advantages of digital signatures over MACs, and one advantage of MACs over signatures.

**A:** Signatures advantages: (1) **No key distribution problem** — any verifier uses the public vk without needing a shared secret. (2) **Public verifiability** — anyone can verify. (3) **Non-repudiation and transferability** — a signature can be shown to a judge or third party to prove origin. MAC advantage: (1) **Computational efficiency** — MACs based on block ciphers are orders of magnitude faster than signature schemes based on RSA or discrete-log, which require expensive modular exponentiation.

---

## Lecture 52: RSA Signatures

### Summary
- **Plain RSA Signature**: Sign(sk=(N,d), m) = m^d mod N; Vrfy(vk=(N,e), m, σ) checks σ^e ≡ m (mod N). The message space is Z*_N.
- The intuitive security argument (forging requires computing m^d mod N without knowing d, which seems like the RSA problem) is **flawed** for two reasons.
- **Attack 1 — No-Message Attack**: Adversary picks random σ* ∈ Z*_N, computes m* = (σ*)^e mod N. The pair (m*, σ*) is a valid signature. Adversary had no target message; it fabricated both message and signature by walking "backwards." This is a valid forgery per the definition.
- **Attack 2 — Chosen-Message Attack (Multiplicativity)**: To forge on target m*, adversary picks m_1 randomly from Z*_N, sets m_2 = m* · m_1^{-1} mod N. Queries signing oracle for σ_1 = m_1^d, σ_2 = m_2^d. Sets σ* = σ_1 · σ_2 mod N. Since RSA is multiplicative: σ* = (m_1·m_2)^d = (m*)^d. This is a perfect forgery with probability 1.
- **RSA Full Domain Hash (RSA-FDH)**: To fix plain RSA, apply a transformation H: {0,1}* → Z*_N before signing. Sign(sk, m) = H(m)^d mod N; Vrfy: check σ^e ≡ H(m) mod N.
- RSA-FDH is **NOT** simply hash-and-sign on a secure fixed-length scheme (since plain RSA is not secure), but it is provably secure in the **Random Oracle Model (ROM)**.
- Three necessary properties of H for RSA-FDH: (1) **Collision resistance** — prevents trivial forgery; (2) **No multiplicative structure** — prevents the chosen-message attack (H(m) ≠ H(m_1)·H(m_2) should be computationally hard); (3) **One-wayness** — prevents the no-message attack.
- Whether these three properties suffice is unknown; the ROM provides a clean proof.

### Key Definitions & Results

- **Plain RSA Signature**: Gen: run GenRSA → (N,e,d). vk=(N,e), sk=(N,d). Sign(sk,m) = m^d mod N. Vrfy(vk, m, σ): accept iff σ^e ≡ m (mod N).
- **No-Message Attack on Plain RSA**: Choose σ* at random, set m* = (σ*)^e mod N. (m*, σ*) is a valid (message, signature) pair — a forgery without any oracle query.
- **Multiplicativity of RSA**: (m_1·m_2)^d = m_1^d · m_2^d (mod N). This allows combining signatures on m_1 and m_2 to get a signature on m_1·m_2.
- **Chosen-Message Forgery on Plain RSA**: To forge on m*, choose m_1 ← Z*_N, m_2 = m*·m_1^{-1}. Query oracle for σ_1, σ_2. Output σ* = σ_1·σ_2 mod N.
- **RSA Full Domain Hash (RSA-FDH)**: Key gen same as RSA. Public H: {0,1}* → Z*_N. Sign(sk,m) = H(m)^d mod N. Vrfy(vk, m, σ): accept iff σ^e ≡ H(m) mod N.
- **Security of RSA-FDH**: Proven secure in the Random Oracle Model (ROM). Not a direct application of hash-and-sign since the underlying plain RSA scheme is not secure.
- **Random Oracle Model (ROM)**: H is modeled as a truly random function accessible as an oracle. In the ROM, all three required properties (CR, no multiplicative structure, one-wayness) are guaranteed simultaneously, and the proof accounts for all possible attacks.

### Q&A

**Q:** What are the two flaws in the intuitive argument that plain RSA signatures are secure?

**A:** (1) The RSA hardness assumption only guarantees that computing m^d mod N is hard when m is **chosen at random** from Z*_N. It says nothing about hardness for adversarially chosen m. (2) The RSA assumption does not account for the fact that the adversary gets to see m_i^d mod N for polynomially many **chosen** m_i. Having these values may allow computing (m*)^d without knowing d — specifically through the multiplicative structure of RSA.

---

**Q:** Describe the no-message attack on plain RSA signatures in detail.

**A:** The adversary: (1) Picks an arbitrary σ* ∈ Z*_N. (2) Computes m* = (σ*)^e mod N using the public vk = (N, e). (3) Outputs forgery (m*, σ*). Verification: (σ*)^e mod N = m* by construction, so Vrfy accepts. The adversary queried no signing oracle — hence "no-message attack." The message m* is a random-looking element of Z*_N with no semantic meaning, but it is still a formally valid forgery.

---

**Q:** Prove that the multiplicative chosen-message attack on plain RSA succeeds with probability 1.

**A:** Let the target be m* ∈ Z*_N. (1) Pick m_1 ← Z*_N uniformly at random. (2) Set m_2 = m* · (m_1)^{-1} mod N (computable since m_1 ∈ Z*_N so its inverse exists). (3) Query oracle: σ_1 = m_1^d mod N, σ_2 = m_2^d mod N. (4) Set σ* = σ_1 · σ_2 mod N. Verification: (σ*)^e = (σ_1·σ_2)^e = σ_1^e · σ_2^e = m_1 · m_2 = m_1 · m*·m_1^{-1} = m* (mod N). So σ* is a valid signature on m*, and m* was never queried. The attack succeeds with probability 1.

---

**Q:** What three properties must the transformation H satisfy for RSA-FDH, and which attack does each prevent?

**A:** (1) **Collision resistance**: Prevents the "same-hash" forgery where the adversary obtains a signature on m_i and uses it as a signature on m* ≠ m_i satisfying H(m_i)=H(m*). (2) **No multiplicative algebraic structure**: Prevents the chosen-message attack — if no triple (m, m_1, m_2) satisfies H(m)=H(m_1)·H(m_2) efficiently, the multiplicativity attack fails. (3) **One-wayness (preimage resistance)**: Prevents the no-message attack — given a random x ∈ Z*_N, the adversary cannot find m with H(m)=x, so cannot fabricate a (message, signature) pair by walking backwards.

---

**Q:** Why is RSA-FDH not considered a direct instantiation of the hash-and-sign paradigm, and what model is used to prove its security?

**A:** Hash-and-sign requires the fixed-length signature scheme to be independently secure. Here, the underlying scheme (plain RSA) has been proven **insecure** via multiple attacks. RSA-FDH derives security differently: by assuming H is a **random oracle** (ROM), the combination becomes provably secure. In the ROM, H behaves as a truly random function, which simultaneously satisfies collision resistance, no multiplicative structure, and one-wayness, and the ROM-based security proof additionally rules out all other attack strategies.

---

## Lecture 53: Identification Schemes

### Summary
- An **identification scheme** is a 3-round interactive protocol (commit–challenge–response) allowing a prover to convince a verifier it knows a secret key sk corresponding to a public vk, without revealing sk.
- Defined by four algorithms: Gen, P_1 (prover round 1 — outputs commitment I and state), Verifier (picks random challenge r), P_2 (prover round 2 — computes response s), V (verifier check: V(vk, r, s) = I).
- **Correctness**: Honest execution produces an accepting transcript (I, r, s) where V(vk, r, s) = I.
- **Security**: No PPT eavesdropper who has seen polynomially many transcripts can produce an accepting transcript (I*, r*, s*) while interacting with an honest verifier, except with negligible probability.
- **Schnorr Identification Scheme**: Based on discrete logarithm. vk = (G, q, g, y) where y = g^x. sk = x ∈ Z_q. Commit: pick k ← Z_q, send I = g^k. Challenge: r ← Z_q. Response: s = rx + k mod q. Verify: g^s · y^{-r} = I.
- **Accepting transcript**: Triple (I, r, s) satisfying g^s · y^{-r} = I.
- **Eavesdropping does not help**: The distribution of real transcripts (I, r, s) is identical to simulated transcripts generated without knowing x (pick r, s randomly; set I = g^s · y^{-r}). Hence eavesdropping reveals nothing about x.
- **Why simulation does not allow impersonation**: The simulator must fix r and s before committing I, i.e., it must guess the verifier's challenge in advance. Probability of guessing correctly = 1/q (negligible).
- **Security reduction via Rewinding (Forking Lemma)**: If an adversary A breaks Schnorr ID with probability ε, we can extract the discrete log. Rewind A after it commits I with the same randomness ω, send a different challenge r_2. Obtaining two accepting transcripts (I, r_1, s_1) and (I, r_2, s_2) with r_1 ≠ r_2 yields x = (s_1 - s_2)·(r_1 - r_2)^{-1} mod q.
- **Security bound**: Pr[DLog solver wins] ≥ ε(n)^2 - 1/q. If DLog is hard (LHS negligible) and q is exponential (1/q negligible), then ε(n) must be negligible.

### Key Definitions & Results

- **Identification Scheme**: (Gen, P_1, P_2, V). Gen → (vk, sk). P_1(sk) → (I, state). Verifier sends r ← challenge space. P_2(sk, state, r) → s. V(vk, r, s) = I iff transcript is accepting.
- **Accepting Transcript (Schnorr)**: (I, r, s) where g^s · y^{-r} = I, with I ∈ G, r, s ∈ Z_q.
- **Ident_{A,Π}(n) Experiment**: Challenger generates (vk, sk), gives vk to A. A queries transcript oracle (gets simulated transcripts). A then tries to produce an accepting forgery (I*, r*, s*) by interacting live with challenger (sends I*, receives r*, must produce s*). A wins iff V(vk, r*, s*) = I*.
- **Secure Identification Scheme**: Pr[Ident_{A,Π}(n) = 1] ≤ negl(n) for all PPT A.
- **Schnorr ID Scheme**: sk = x ∈ Z_q (s.t. g^x = y); vk = (G, q, g, y). Round 1: k ← Z_q; I = g^k. Round 2 (challenge): r ← Z_q. Round 3 (response): s = rx + k mod q. Verify: g^s · y^{-r} =? I.
- **Rewinding / Forking Lemma**: To extract x, obtain two accepting transcripts with the same commitment I but different challenges r_1 ≠ r_2. Then x = (s_1 - s_2)(r_1 - r_2)^{-1} mod q.
- **Security Theorem (Schnorr ID)**: If DLog is hard in G, then Schnorr ID is secure. Formally: Pr[DLog wins] ≥ δ(n)^2 - 1/q, where δ(n) = Pr[adversary against ID scheme wins].

### Q&A

**Q:** Describe the 3-round structure of the Schnorr identification scheme, labeling each round's computation and who performs it.

**A:** Round 1 (Prover → Verifier): Prover picks k ← Z_q uniformly at random and sends commitment I = g^k. Round 2 (Verifier → Prover): Verifier picks challenge r ← Z_q uniformly at random and sends r to prover. Round 3 (Prover → Verifier): Prover computes response s = (r·x + k) mod q and sends s. Verification: Verifier checks g^s · y^{-r} = I. This holds because g^s · y^{-r} = g^{rx+k} · g^{-rx} = g^k = I.

---

**Q:** Why does an eavesdropper who has seen many Schnorr transcripts still learn nothing about x?

**A:** The distribution of a real transcript (I, r, s) is **identical** to a simulated transcript generated without knowing x: pick r, s ← Z_q uniformly at random and set I = g^s · y^{-r}. In both cases: r is uniform over Z_q (picked by verifier in real, directly in simulation); s is uniform over Z_q (in real, k is random and s = rx+k, so s is uniformly random; in simulation, s is directly random); I is determined by g^s · y^{-r} in both. Since the distributions are identical, no information about x leaks from transcripts.

---

**Q:** Explain why the simulation strategy for generating transcripts cannot be used to impersonate the prover in an online interaction.

**A:** The simulation strategy requires fixing r and s first, then computing I = g^s · y^{-r}. This means the adversary must guess the verifier's challenge r in advance before committing I. In an honest execution, the verifier picks r after seeing the commitment I. If the adversary commits I and then the verifier sends a challenge r': the adversary's pre-chosen r only equals r' with probability 1/|Z_q| = 1/q, which is negligible for large q. Thus, the simulation trick does not provide a viable impersonation strategy.

---

**Q:** State and sketch the proof of the security theorem for the Schnorr identification scheme.

**A:** **Theorem**: If DLog is hard in G, the Schnorr ID scheme is secure, and specifically: Pr[DLog_{A_DLog}(n)=1] ≥ δ(n)^2 - 1/q. **Proof sketch (Rewinding)**: Build A_DLog that receives y = g^x and must find x. It sets vk = (G,q,g,y) and invokes A (adversary against ID) giving it transcripts (simulated, without knowing x). A commits I. A_DLog sends challenge r_1; gets response s_1. A_DLog **rewinds** A to the commit step (same randomness ω), sends a fresh r_2 ≠ r_1; gets s_2. If (I, r_1, s_1) and (I, r_2, s_2) are both accepting and r_1 ≠ r_2, then from g^{s_1} y^{-r_1} = I = g^{s_2} y^{-r_2}: g^{s_1-s_2} = y^{r_1-r_2} = g^{x(r_1-r_2)}, so x = (s_1-s_2)(r_1-r_2)^{-1} mod q. By Jensen's inequality and probability analysis: Pr[success] ≥ δ(n)^2 - 1/q. Since DLog is hard (LHS ≈ 0) and 1/q is negligible, δ(n) must be negligible.

---

**Q:** Define an accepting transcript in the Schnorr scheme and explain the correctness of verification.

**A:** A triple (I, r, s) with I ∈ G and r, s ∈ Z_q is an **accepting transcript** iff g^s · y^{-r} = I. Correctness: In an honest execution, I = g^k, and s = rx + k mod q. Verification: g^s · y^{-r} = g^{rx+k} · (g^x)^{-r} = g^{rx+k} · g^{-rx} = g^k = I. So an honestly generated transcript is always accepting.

---

## Lecture 54: Schnorr Signature Scheme and TLS/SSL

### Summary
- **Fiat-Shamir Heuristic**: A generic transformation converting any 3-round (commit–challenge–response) identification scheme into a digital signature scheme in the Random Oracle Model.
- The key insight: in a signature scheme, the signer plays the role of both prover and verifier. The challenge r is no longer sent by the verifier; instead, the signer computes r := H(I, m) where H is a random oracle. This forces r to be effectively random (no cheating prover can control it).
- **Fiat-Shamir applied to Schnorr ID → Schnorr Signature Scheme**: vk = (G, q, g, y); sk = x. To sign m: pick k ← Z_q; compute I = g^k; r = H(I, m); s = rx + k mod q. Signature = (r, s). Verify: recompute I' = g^s · y^{-r}; accept iff H(I', m) = r.
- Security of Fiat-Shamir: proven in the ROM. If underlying ID scheme is secure, resulting signature scheme is unforgeable.
- Schnorr patented the scheme; NIST developed **DSA (Digital Signature Algorithm)** as a variant. When instantiated over elliptic curve groups: **ECDSA (Elliptic Curve Digital Signature Algorithm)**.
- **TLS/SSL overview**: Two sub-protocols: (1) **Handshake protocol** — authenticated key exchange using public-key cryptography (Key Encapsulation Mechanism + certificates + MAC-based transcript authentication); (2) **Record-layer protocol** — authenticated symmetric encryption using established keys.
- SSL handshake steps: Client sends supported ciphersuites + nonce N_c. Server replies with ciphersuites, nonce N_s, its public key (KEM) and certificate. Client verifies certificate using pre-embedded CA vk. Client runs KEM encapsulation → (pmk, c); sends c + MAC of transcript to server. Server decapsulates → pmk, verifies MAC, derives master key mk = KDF(N_c, N_s, pmk), runs PRG(mk) → (k_c, k_c', k_s, k_s'). Both sides use authenticated encryption: server uses (k_s, k_s'), client uses (k_c, k_c').

### Key Definitions & Results

- **Fiat-Shamir Heuristic**: Transform ID scheme Π = (Gen, P_1, P_2, V) into signature scheme Π_sign = (Gen, Sign, Vrfy) by: Sign(sk, m): compute I = P_1(sk)[commitment]; r = H(I, m); s = P_2(sk, state, r). Output σ = (r, s). Vrfy(vk, m, σ=(r,s)): compute I' = V(vk, r, s); accept iff H(I', m) = r.
- **Challenge generation in Fiat-Shamir**: r := H(I, m) where H is a random oracle — links the challenge to both the commitment and the message being signed.
- **Schnorr Signature Scheme**: vk = (G, q, g, y); sk = x ∈ Z_q. H: {0,1}* → Z_q (ROM). Sign(sk, m): k ← Z_q; I = g^k; r = H(I,m); s = rx+k mod q. σ = (r,s). Vrfy(vk, m, σ): I' = g^s · y^{-r}; accept iff H(I', m) = r.
- **DSA (Digital Signature Algorithm)**: NIST-standardized variant of Schnorr signature scheme (avoiding Schnorr's patent).
- **ECDSA (Elliptic Curve DSA)**: DSA instantiated over elliptic curve groups. Widely used in practice.
- **SSL/TLS Handshake**: Authenticated key exchange using KEM + certificates + KDF + PRG.
- **Premaster Key (pmk)**: Secret generated by client via KEM encapsulation; shared with server via KEM decapsulation.
- **Master Key (mk)**: Derived via KDF(N_c, N_s, pmk). Keys k_c, k_c', k_s, k_s' derived via PRG(mk).
- **Record Layer**: Authenticated encryption using symmetric keys established in the handshake.

### Q&A

**Q:** Explain the Fiat-Shamir heuristic: what problem it solves, what it does, and the role of the random oracle.

**A:** **Problem**: A 3-round identification scheme requires an interaction (the verifier must send the challenge). This cannot be directly used as a signature scheme (which is non-interactive). **Solution (Fiat-Shamir)**: The signer simulates the verifier's role by computing the challenge as r = H(I, m), where H is modeled as a random oracle. Since H behaves as a truly random function, the signer has no control over r (even if corrupt) — it is as random as if an external verifier chose it. The message m is embedded in the hash to bind the challenge to the specific message being signed. The resulting signature σ = (r, s) can be verified non-interactively. **Role of ROM**: In the ROM, H is truly random, ensuring r is uniformly distributed over the challenge space regardless of the signer's behavior, which is essential for the security proof.

---

**Q:** Write out the complete signing and verification algorithms for the Schnorr signature scheme.

**A:** **Setup**: Public parameters (G, q, g) — cyclic group of prime order q with generator g. Hash function H: {0,1}* → Z_q (random oracle). vk = (G, q, g, y) where y = g^x; sk = x ∈ Z_q. **Sign(sk=x, m)**: (1) Pick k ← Z_q uniformly at random. (2) Compute I = g^k. (3) Compute r = H(I, m). (4) Compute s = (r·x + k) mod q. (5) Output σ = (r, s). **Vrfy(vk, m, σ=(r,s))**: (1) Compute I' = g^s · y^{-r}. (2) Compute H(I', m). (3) Accept (output 1) iff H(I', m) = r; else output 0.

---

**Q:** At a high level, describe the SSL handshake protocol and identify which cryptographic primitives are used at each stage.

**A:** (1) **Client → Server**: Client sends supported ciphersuites and nonce N_c. (2) **Server → Client**: Server sends ciphersuites, nonce N_s, its KEM public key, and a digital certificate (issued by a CA). Primitive: **Digital signatures** (for certificate). (3) **Certificate verification**: Client verifies the certificate using the CA's vk (pre-embedded in browser). Primitive: **Signature verification**. (4) **Client → Server**: Client runs KEM encapsulation → (pmk, c); sends c and a MAC of the full transcript using mk. Primitives: **KEM** (public-key), **MAC** (symmetric). (5) **Server**: Decapsulates c → pmk. Verifies client's MAC. Derives mk = KDF(N_c, N_s, pmk) and runs PRG(mk) → (k_c, k_c', k_s, k_s'). Primitives: **KDF**, **PRG**. (6) **Record Layer**: Server uses (k_s, k_s') for authenticated encryption; client uses (k_c, k_c'). Primitive: **Authenticated encryption** (symmetric).

---

**Q:** Why does the Fiat-Shamir transformation force even a cheating signer to produce a uniformly random challenge?

**A:** In the Fiat-Shamir transformation, the challenge is r = H(I, m). In the ROM, H is a truly random function — it maps each distinct input (I, m) to an independently, uniformly random output over Z_q. A cheating signer could try to manipulate I to get a favorable r, but since H is a random oracle (independent of everything the signer controls), the output H(I, m) is uniformly random over Z_q regardless of how I is chosen. The signer cannot predict or bias r before committing I. This is the key security guarantee the ROM provides.

---

**Q:** What is the relationship between Schnorr signatures, DSA, and ECDSA?

**A:** **Schnorr signatures** are obtained by applying the Fiat-Shamir heuristic to the Schnorr identification scheme. Schnorr patented the identification scheme, making the resulting signature scheme unavailable for free use. NIST therefore developed **DSA** as a patent-free variant of the Schnorr-based construction, suitable for standardization. **ECDSA** is DSA instantiated over the group of points on an elliptic curve modulo a prime. ECDSA offers the same security as DSA but with smaller key sizes (due to the hardness of the elliptic curve discrete log problem), making it more efficient and widely used in practice (e.g., TLS, Bitcoin).

---

## Lecture 55: Number Theory

### Summary
- **Modular arithmetic**: a mod N = r where a = qN + r, 0 ≤ r < N. a ≡ b (mod N) iff N | (a-b). Operations (addition, subtraction, multiplication) preserve mod N; division is not well-defined.
- **Trick**: Reduce operands mod N before multiplying, then reduce the result — computationally advantageous.
- **Modular exponentiation (naive)**: Computing a^b mod N by repeated multiplication requires O(b) multiplications = O(2^n) operations (exponential in the bit-length n). Not usable in practice.
- **Square-and-Multiply Algorithm**: Computes a^b mod N in O(n) modular multiplications (at most 2n), where n is the bit-length of the exponent b. Method: express b in binary (LSB to MSB); iteratively square the current power; multiply into accumulator only when the current bit is 1.
- **Prime numbers**: p > 1 is prime if its only factors are 1 and p. Every integer ≥ 1 has a unique prime factorization (Fundamental Theorem of Arithmetic). Infinitely many primes exist.
- **Primality testing**: Naive algorithm checks divisors up to √p — runs in O(√p) = O(2^{n/2}) operations (exponential). **AKS algorithm** (Agrawal-Kayal-Saxena, IIT Kanpur, 2002): first deterministic polynomial-time primality test — correct but slow in practice. **Miller-Rabin**: randomized, very fast, negligible error probability; used in practice.
- **GCD**: gcd(a,b) = greatest common divisor. a and b are **co-prime** (relatively prime) if gcd(a,b)=1. **Euclid's algorithm**: gcd(a,b) = gcd(b, a mod b); repeat until remainder = 0. Time complexity: O(log b) divisions (Lame's theorem: if Euclidean algorithm uses n divisions, b ≥ F_{n+1}, where F_k is the k-th Fibonacci number; since F_k ≥ α^{k-2}, n ≤ 5·log_{10}(b)).
- **Bezout's theorem**: gcd(a,b) = s·a + t·b for some integers s, t (Bezout coefficients).
- **Extended Euclidean Algorithm**: Computes gcd(a,b) and Bezout coefficients s, t simultaneously via forward bookkeeping (no backtracking needed in actual implementation).
- **Multiplicative inverse mod N**: b = a^{-1} mod N iff a·b ≡ 1 (mod N). Exists iff gcd(a,N) = 1. Computed via Extended Euclidean: gcd(a,N)=1 → Bezout gives s,t s.t. s·a + t·N = 1 → s·a ≡ 1 (mod N) → s = a^{-1} mod N.

### Key Definitions & Results

- **Modular arithmetic**: a mod N = r where a = qN+r, 0 ≤ r < N. Congruence: a ≡ b (mod N) iff N|(a-b).
- **Arithmetic rules**: (a±b) mod N = ((a mod N) ± (b mod N)) mod N; same for multiplication. Division not defined in general.
- **Square-and-Multiply**: Computes a^b mod N in O(n) multiplications (n = bit-length of b ≈ log_2 b). At most 2n total multiplications (one squaring + at most one multiplication per bit).
- **AKS Primality Test (2002)**: First deterministic polynomial-time primality testing algorithm; by Agrawal, Kayal, Saxena (IIT Kanpur). Error-free but not used in practice due to large polynomial constants.
- **Miller-Rabin Primality Test**: Randomized poly-time algorithm; fast but has a small (negligible) error probability (may call a composite number prime).
- **Euclid's GCD Algorithm**: gcd(a,b) = gcd(b, a mod b). Terminates when remainder = 0. O(log b) steps by Lame's theorem.
- **Lame's Theorem**: If Euclid's algorithm requires n divisions for gcd(a,b), then b ≥ F_{n+1} (Fibonacci). Asymptotically: n ≤ 5·log_{10}(b).
- **Bezout's Theorem**: For any integers a,b: gcd(a,b) = s·a + t·b for some s,t ∈ Z.
- **Multiplicative Inverse mod N**: a^{-1} mod N exists iff gcd(a,N)=1. If gcd(a,N)=1, Extended Euclidean gives s s.t. s·a ≡ 1 (mod N), so s = a^{-1} mod N.

### Q&A

**Q:** Why is naive modular exponentiation exponential, and how does square-and-multiply solve this?

**A:** Naively computing a^b mod N requires b-1 multiplications. Since b is an n-bit number, b can be as large as 2^n, making this O(2^n) — exponential in the bit-length n. **Square-and-Multiply**: Express b in binary. Starting from the LSB: in each of the n bit-positions, (1) square the current power (always done), and (2) optionally multiply into an accumulator (only when the current bit is 1). This requires at most 2n multiplications total. Since n = O(log b), this is polynomial in n — a poly-time algorithm.

---

**Q:** State the condition for the existence of a multiplicative inverse of a mod N, and show how to compute it.

**A:** **Condition**: a^{-1} mod N exists iff gcd(a, N) = 1 (a and N are co-prime). **Computation**: Run the Extended Euclidean Algorithm on inputs a and N. Since gcd(a, N) = 1, Bezout's theorem guarantees integers s, t such that s·a + t·N = 1. Taking both sides mod N: s·a + t·N ≡ s·a (mod N) = 1 (mod N), since t·N ≡ 0 (mod N). Therefore s ≡ a^{-1} (mod N). The Extended Euclidean Algorithm finds s in O(log N) divisions.

---

**Q:** State Bezout's theorem and explain how it connects to the Extended Euclidean Algorithm.

**A:** **Bezout's Theorem**: For any nonzero integers a, b, there exist integers s, t (Bezout coefficients) such that gcd(a,b) = s·a + t·b. The **Extended Euclidean Algorithm** is a modification of Euclid's algorithm that maintains extra variables tracking how the current remainder can be expressed as a linear combination of the original inputs a and b. At each step, as the algorithm computes r = a mod b and updates (a,b) ← (b,r), it also updates the coefficients correspondingly. When the algorithm terminates with remainder 0, the last non-zero remainder is gcd(a,b) and the maintained coefficients yield the Bezout representation. This runs in the same O(log b) time as the basic GCD algorithm.

---

**Q:** What is the AKS algorithm and why is Miller-Rabin preferred in practice despite AKS being theoretically superior?

**A:** **AKS (2002)**: A deterministic polynomial-time algorithm for primality testing, created by Agrawal, Kayal, and Saxena at IIT Kanpur — the first poly-time deterministic primality test. It is completely error-free: if AKS says p is prime, p is definitely prime. **Miller-Rabin**: A randomized poly-time algorithm with a small (negligible) error probability — it may incorrectly label a composite as prime, but with negligible probability. **Why Miller-Rabin in practice**: Even though AKS is polynomial, the polynomial has large hidden constants making it much slower in practice than Miller-Rabin, which is extremely fast. For cryptographic purposes, the negligible error of Miller-Rabin is tolerable, and its speed advantage is decisive.

---

**Q:** Use square-and-multiply to outline computing a^{53} mod N and count the multiplications needed.

**A:** Binary representation of 53: 53 = 110101_2 = 2^5 + 2^4 + 2^2 + 2^0. So a^{53} = a^{32} · a^{16} · a^4 · a^1. Steps (LSB to MSB of 53 = 1,0,1,0,1,1): acc=1; current_power=a. Bit=1: acc = a^1; square → a^2. Bit=0: no multiply; square → a^4. Bit=1: acc = a^1·a^4=a^5; square → a^8. Bit=0: no multiply; square → a^{16}. Bit=1: acc = a^5·a^{16}=a^{21}; square → a^{32}. Bit=1: acc = a^{21}·a^{32}=a^{53}. Squarings: 5; multiplications: 4 (for bit=1 positions). Total: 9 modular multiplications, versus 52 for the naive approach.

---

## Lecture 56: Secret Sharing

### Summary
- **Secret sharing** solves the problem of distributing a secret s among n parties so that only authorized subsets can reconstruct it.
- **(n, t) Secret Sharing**: Any set of ≥ t+1 shareholders can reconstruct s; any set of ≤ t shareholders learns nothing about s (perfect secrecy for computationally unbounded adversaries).
- **Additive Secret Sharing ((n, n-1) threshold)**: Secret space = {0,1}^l. Dealer picks s_1,...,s_{n-1} uniformly at random; sets s_n = s ⊕ s_1 ⊕ ... ⊕ s_{n-1}. Gives s_i to party P_i. Any n-1 parties learn nothing about s (the missing share acts as a one-time pad). All n parties XOR their shares to recover s.
- **Replicated Secret Sharing**: For any threshold t < n-1, run an independent (|T|, |T|-1) additive secret sharing for every subset T of size t+1. Party P_i receives all shares for subsets containing it. Any t+1 parties can reconstruct; any t parties are always missing at least one share. Drawback: exponential number of shares (C(n, t+1) subsets).
- **Shamir's Secret Sharing**: Elegant polynomial-based scheme for any (n, t). Over a finite field F (|F| ≥ n), dealer picks random t-degree polynomial f(X) with f(0) = s. Share for P_i is s_i = f(α_i), for publicly known distinct α_1,...,α_n ∈ F \ {0}. Reconstruction: any t+1 shareholders interpolate f(X) via Lagrange, then compute f(0) = s. Privacy: any t shares are independent of s.
- **Lagrange Interpolation**: Given t+1 points (x_i, y_i) with distinct x_i, the unique t-degree polynomial through them is f(X) = Σ_{i=1}^{t+1} y_i · δ_i(X), where δ_i(X) = Π_{j≠i}(X-x_j)/Π_{j≠i}(x_i-x_j) (Lagrange basis polynomials). δ_i(x_i)=1, δ_i(x_j)=0 for j≠i.
- **Privacy proof for Shamir**: |F_{s,t}| = |F|^t (t-degree polynomials with constant term s). Given any t shares s_1,...,s_t (at known α_i), for any two secrets s ≠ s', there exists a unique polynomial in F_{s,t} and a unique polynomial in F_{s',t} that produce those t shares. Both occur with probability 1/|F|^t. Hence the shares are identically distributed regardless of whether the secret is s or s'.

### Key Definitions & Results

- **(n, t) Secret Sharing**: Dealer distributes shares s_1,...,s_n to n parties s.t.: (Privacy) any coalition of ≤ t parties learns nothing about s; (Correctness) any coalition of ≥ t+1 parties can reconstruct s.
- **Additive ((n, n-1)) Secret Sharing**: s_1,...,s_{n-1} ← {0,1}^l uniformly; s_n = s ⊕ s_1 ⊕...⊕ s_{n-1}. Reconstruct: s = s_1 ⊕...⊕ s_n. Privacy holds because missing share (a random value) acts as one-time pad.
- **Replicated Secret Sharing**: For every subset T ⊆ {P_1,...,P_n} with |T|=t+1, run an independent (t+1, t) additive sharing of s. Share for P_i = all shares received across all T containing P_i. Exponentially many shares.
- **Shamir's (n,t) Secret Sharing**: Field F with |F|≥n; distinct nonzero α_1,...,α_n ∈ F (public). Dealer: pick random a_1,...,a_t ∈ F; set f(X) = s + a_1·X + ... + a_t·X^t. Share for P_i: s_i = f(α_i). Reconstruct (from any t+1 shares): Lagrange interpolation of f(X); output f(0) = s.
- **Lagrange Interpolation Formula**: f(X) = Σ_{i=1}^{t+1} y_i · δ_i(X) where δ_i(X) = Π_{j≠i} (X-x_j) / (x_i-x_j). Requires distinct x_i (so denominators are nonzero and inverses exist in F).
- **Privacy of Shamir (Formal)**: |F_{s,t}| = |F|^t. For any t shares s_1,...,s_t and any two secrets s≠s', there is exactly one polynomial in F_{s,t} and one in F_{s',t} consistent with those shares. Each occurs with probability 1/|F|^t. So Pr[secret=s | shares] = Pr[secret=s' | shares] — shares are independent of the secret.

### Q&A

**Q:** Describe Shamir's secret sharing scheme for parameters (n=5, t=2): how shares are created and how reconstruction works.

**A:** **Setup**: Finite field F with |F|≥5; distinct nonzero α_1,...,α_5 ∈ F. **Sharing**: Dealer has secret s = f(0). Picks random a_1, a_2 ∈ F; forms f(X) = s + a_1·X + a_2·X^2 (degree-2 polynomial). Computes s_i = f(α_i) for i=1,...,5. Sends s_i to P_i over private channel. **Reconstruction** (any 3 parties, say P_1, P_2, P_3): They have points (α_1, s_1), (α_2, s_2), (α_3, s_3). Three points uniquely determine a degree-2 polynomial. Apply Lagrange interpolation: f(X) = s_1·δ_1(X) + s_2·δ_2(X) + s_3·δ_3(X). Evaluate at X=0: s = f(0). **Privacy**: Any 2 parties have 2 points on an unknown degree-2 polynomial — infinitely many polynomials pass through 2 points (over F, precisely |F| polynomials for each possible secret), so 2 parties learn nothing about s.

---

**Q:** Prove the privacy property of additive (n, n-1) secret sharing when the missing party is P_1.

**A:** The adversary controls P_2,...,P_n and sees s_2,...,s_n. From these, can they learn s? Consider the share s_n = s ⊕ s_1 ⊕ s_2 ⊕...⊕ s_{n-1}. The adversary knows s_2,...,s_{n-1} and s_n. From their perspective: s_n = s ⊕ s_1 ⊕ (s_2⊕...⊕s_{n-1}). Let K = s_2⊕...⊕s_{n-1} (known to adversary). Then s_n = (s ⊕ s_1) ⊕ K, so s ⊕ s_1 = s_n ⊕ K (known). But s_1 is chosen uniformly at random from {0,1}^l independently of s. So s = (s_n ⊕ K) ⊕ s_1 is a uniformly random value from {0,1}^l (one-time pad), completely independent of the actual secret s. Formally, for any s, s': Pr[secret=s | s_2,...,s_n] = Pr[secret=s' | s_2,...,s_n] = 1/2^l. Hence adversary learns nothing about s.

---

**Q:** State the Lagrange interpolation formula and explain why the x-values must be distinct.

**A:** **Lagrange interpolation**: Given t+1 pairs (x_1,y_1),...,(x_{t+1},y_{t+1}) with distinct x_i ∈ F, the unique t-degree polynomial through these points is f(X) = Σ_{i=1}^{t+1} y_i · δ_i(X), where δ_i(X) = Π_{j=1, j≠i}^{t+1} (X - x_j) / (x_i - x_j). **Why distinct x_i required**: The denominator of δ_i(X) is Π_{j≠i}(x_i - x_j). If any two x-values are equal, say x_i = x_j for some i≠j, this denominator is zero. In a field, division by zero is undefined — equivalently, (x_i - x_j)^{-1} does not exist. Distinctness ensures all denominators are nonzero elements of F, making their multiplicative inverses well-defined, which is required for computing δ_i(X) over the field.

---

**Q:** Why is replicated secret sharing inefficient, and how does Shamir's scheme overcome this?

**A:** **Replicated SS**: Runs an independent additive sharing for every subset T ⊆ {P_1,...,P_n} of size t+1. The number of such subsets is C(n, t+1). For t ≈ n/2, this is exponential in n — the dealer must compute and distribute exponentially many sub-shares, and each party stores an exponential number of values. This makes the scheme impractical for moderate to large n. **Shamir's scheme**: Uses a single t-degree polynomial. The dealer computes n evaluations (one per party) — O(n) field operations. Each party stores a single field element. Reconstruction requires at most t+1 parties to perform Lagrange interpolation — O(t^2) field operations. The whole scheme is polynomial in n and t, making it efficient for any values of n and t.

---

**Q:** In Shamir's scheme, how many polynomials of degree t with constant term s pass through t given points, and what does this imply about privacy?

**A:** The set F_{s,t} of t-degree polynomials over F with constant term s has size |F|^t (since the t non-constant coefficients a_1,...,a_t are each chosen freely from F, while a_0 = s is fixed). Given any t shares s_1,...,s_t at known distinct points α_1,...,α_t, together with the fixed constant term constraint f(0)=s, there are t+1 total constraints on a degree-t polynomial. By Lagrange interpolation, t+1 points uniquely determine a t-degree polynomial — so exactly one polynomial in F_{s,t} is consistent with those t shares. This same polynomial occurs with probability 1/|F|^t (since the t non-constant coefficients are chosen uniformly). By the same argument, for any s' ≠ s, exactly one polynomial in F_{s',t} is consistent with those same t shares, also with probability 1/|F|^t. Therefore, the probability of any particular set of t shares does not depend on whether the secret is s or s': the shares are perfectly independent of the secret.

---

## Lecture 57: Zero-Knowledge Protocols — Part I

### Summary
- **Zero-knowledge proof**: An interactive protocol between a prover (with witness w) and a verifier (with problem instance x) that convinces the verifier x has a valid witness, without revealing anything about w.
- Defined with respect to a binary relation R. (x, w) ∈ R means w is a witness (solution) for instance x.
- **Three properties**: (1) **Completeness**: If (x,w) ∈ R and both parties are honest, verifier accepts with high probability. (2) **Soundness**: If prover does not have a valid witness, verifier rejects with high probability (regardless of prover's strategy). (3) **Zero-knowledge**: If prover is honest, a corrupt verifier learns nothing about w from the transcript.
- **Graph Isomorphism (GI) relation**: x = (G_1, G_2) (two graphs); w = Π (bijection from V(G_1) to V(G_2) showing isomorphism). GI is not believed to be NP-complete.
- **ZK protocol for GI (3-round)**: Repeated k times for soundness amplification. Each round: (1) Prover picks random permutation σ of V(G_2), sends H = σ(G_2) (isomorphic copy of G_2). (2) Verifier picks challenge i ∈ {1, 2} uniformly at random. (3) Prover responds: if i=2, response ρ = σ; if i=1, response ρ = σ ∘ Π (composition of mappings). Verifier checks ρ is an isomorphism from G_i to H. All k rounds must succeed.
- **Completeness** of GI ZK: Honest prover who knows Π can always respond correctly regardless of i.
- **Soundness** of GI ZK: Cheating prover succeeds in one round only by guessing i in advance — probability 1/2. Over k rounds: probability ≤ (1/2)^k — negligible for large k.
- **Zero-knowledge** of GI: In each round, if i=2, response reveals σ (random, reveals nothing about Π). If i=1, response reveals σ ∘ Π — but σ is fresh random each round, masking Π. Corrupt verifier cannot extract Π even after k rounds.

### Key Definitions & Results

- **Binary Relation R**: Set of pairs (x, w); x = problem instance, w = witness for x. E.g., R_{GI} = {((G_1,G_2), Π) : Π is an isomorphism from G_1 to G_2}.
- **Zero-Knowledge Proof System for R**: Two PPT algorithms (P, V). P has input (x, w) with (x,w) ∈ R; V has input x. At end, V outputs accept or reject.
- **Completeness**: If (x,w) ∈ R and both honest, Pr[V accepts] ≈ 1.
- **Soundness**: If prover has no valid w (i.e., ∀w, (x,w) ∉ R), then for any prover strategy P*, Pr[V accepts] ≤ negl.
- **Zero-Knowledge Property**: For any corrupt verifier V*, the distribution of the transcript (V*'s view) is independent of the witness w. Formally: ∃ a simulator S such that S(x) ≈ transcript of real interaction (without knowing w).
- **GI Zero-Knowledge Protocol (one round)**: Prover picks σ randomly; sends H=σ(G_2). Verifier sends challenge i ∈ {1,2}. Prover sends ρ: if i=2, ρ=σ; if i=1, ρ=σ∘Π. Verifier accepts iff ρ is isomorphism from G_i to H.
- **Soundness of GI-ZK**: Cheating prover succeeds in one round with probability ≤ 1/2. Over k rounds: ≤ (1/2)^k.
- **ZK of GI**: Each round's response is either σ (uniform random, independent of Π) or σ∘Π (a composition with a fresh random σ, effectively random, independent of Π). No information about Π leaks.

### Q&A

**Q:** Define the three required properties of a zero-knowledge proof system: completeness, soundness, and zero-knowledge. For each, state which party may be corrupt.

**A:** **(1) Completeness** (honest prover, honest verifier): If (x,w) ∈ R and both P and V follow the protocol, then Pr[V outputs accept] ≥ 1 - negl(n). No party is corrupt. **(2) Soundness** (corrupt prover): If no valid witness w exists for x (i.e., for all w, (x,w) ∉ R), then for any (possibly cheating) prover strategy P*, Pr[V outputs accept] ≤ negl(n). The prover is potentially corrupt; the verifier is honest. **(3) Zero-Knowledge** (corrupt verifier): If (x,w) ∈ R and the prover is honest, then for any (possibly cheating) verifier V*, the distribution of V*'s view of the protocol is computationally (or statistically, or perfectly) independent of w. The verifier is potentially corrupt; the prover is honest.

---

**Q:** Describe the graph isomorphism ZK protocol in detail for one round, and verify the completeness property.

**A:** **Common input**: Graphs G_1, G_2. **Prover's private input**: Isomorphism Π: V(G_1) → V(G_2). **Round 1** (Prover → Verifier): Pick σ ← Sym(V(G_2)) uniformly at random. Compute H = σ(G_2) (apply σ to all vertices of G_2). Send H to verifier. **Round 2** (Verifier → Prover): Pick challenge i ← {1, 2} uniformly at random. Send i. **Round 3** (Prover → Verifier): If i=2: send ρ = σ. If i=1: send ρ = σ ∘ Π. **Verification**: Check ρ is an isomorphism from G_i to H. **Completeness**: If prover is honest and knows Π: If i=2: ρ=σ and σ is an isomorphism from G_2 to H by construction. ✓ If i=1: ρ = σ∘Π. Π maps G_1 → G_2 (isomorphism), and σ maps G_2 → H (isomorphism), so ρ = σ∘Π maps G_1 → H (isomorphism). ✓ In both cases, the round succeeds with probability 1.

---

**Q:** Analyze the soundness of the GI zero-knowledge protocol when repeated k times.

**A:** Suppose the prover is corrupt and the graphs G_1, G_2 are not isomorphic (or the prover doesn't know Π). In any single round, the prover commits H before seeing the challenge i. To succeed in a round, the prover must produce a valid isomorphism from G_i to H. If G_1 and G_2 are not isomorphic, H cannot be simultaneously isomorphic to both G_1 and G_2 — so the prover can at best commit H that is isomorphic to one of G_1 or G_2. The only way to succeed is to guess i correctly in advance (before committing H). Pr[guess correct] = 1/2. Over k independent rounds (with fresh i and fresh H each time), Pr[cheating prover succeeds in all k rounds] = (1/2)^k. By setting k sufficiently large (e.g., k = 100), this probability (1/2)^{100} is negligible, giving overwhelming soundness.

---

**Q:** Explain why the ZK property holds in the graph isomorphism protocol: what does the verifier learn, and why doesn't it reveal Π?

**A:** In each round, the verifier sees: (1) H = σ(G_2) — an isomorphic copy of G_2 under a fresh random σ, completely independent of Π. (2) The challenge i. (3) The response ρ: if i=2, ρ=σ — a uniformly random permutation of V(G_2), revealing nothing about Π. If i=1, ρ=σ∘Π — but σ is a freshly chosen uniform random permutation. The composition of any fixed Π with a uniform random σ is itself a uniform random permutation (σ serves as a one-time pad for Π). Across rounds, each new round uses an independently chosen σ. Even a corrupt verifier who forces i=1 in every round sees σ_1∘Π, σ_2∘Π,... — each a fresh independent random permutation, from which Π cannot be extracted. The view distribution is identical to what a simulator could generate without knowing Π at all (pick random σ, r, and compute H=σ(G_r)).

---

**Q:** What is the graph isomorphism relation R_{GI}? Give an example of an (x,w) pair that belongs to R_{GI} and one that does not.

**A:** **R_{GI}** = {((G_1, G_2), Π) : Π is a bijection from V(G_1) to V(G_2) such that for all u,v ∈ V(G_1): (u,v) ∈ E(G_1) iff (Π(u), Π(v)) ∈ E(G_2)}. **Example in R_{GI}**: G_1 = triangle (vertices {1,2,3}, edges {(1,2),(2,3),(1,3)}); G_2 = triangle (vertices {a,b,c}, edges {(a,b),(b,c),(a,c)}). The bijection Π(1)=a, Π(2)=b, Π(3)=c maps edges correctly. So ((G_1,G_2), Π) ∈ R_{GI}. **Example not in R_{GI}**: G_1 = triangle (3 vertices, 3 edges); G_2 = path of length 2 (3 vertices, 2 edges). These graphs have different numbers of edges, so no bijection can be an isomorphism. There is no valid witness w, so no pair with these G_1, G_2 belongs to R_{GI}.

---

## Lecture 58: Zero-Knowledge Protocols — Part II

### Summary
- **NP-complete problems**: A problem is NP-complete if (1) given a witness, correctness can be verified in poly-time, and (2) every NP problem can be reduced to it in poly-time. Solving an NP-complete problem in poly-time would imply P=NP.
- Graph isomorphism is in NP but is **not believed to be NP-complete**.
- **3-Coloring Problem**: Given a graph G=(V,E), assign one of 3 colors {c_1,c_2,c_3} to each vertex such that no two adjacent vertices share the same color. The 3-coloring relation R_{3-COL}: (x=(V,E), w=π) where π: V → {c_1,c_2,c_3} and (u,v)∈E ⟹ π(u)≠π(v). **3-coloring is NP-complete.**
- **ZK proof for 3-coloring** (1 round): Prover applies random permutation φ of colors to her coloring π to get new coloring π' = φ∘π. Commits each vertex's color in a locked box (commitment scheme). Verifier challenges with a random edge (i,j) ∈ E. Prover opens boxes i and j. Verifier checks colors of i and j are different.
- Repeated k times; soundness: cheating prover succeeds in one round with probability ≤ 1/|E| ≈ 1/n^2. Over k rounds: ≤ (1/|E|)^k — negligible for large k.
- **Zero-knowledge**: In each round, verifier sees only two revealed colors (for edge endpoints) — always distinct, and the color permutation φ is freshly random in each round. No information about original π leaks.
- **Locked boxes = Commitment scheme**: Two properties needed: (1) **Hiding** — Bob cannot learn the committed color without Alice's key. (2) **Binding** — Alice cannot change the committed value after committing.
- **Key insight**: Since 3-coloring is NP-complete, a ZK proof system for 3-coloring implies ZK proofs exist for **all NP problems** (via poly-time reductions).
- **Application — Passive-to-Active Compiler**: Any passively secure multiparty computation (MPC) protocol π_f can be compiled into a maliciously secure protocol. Each party proves (in ZK) that its messages are computed correctly according to π_f and its private input/randomness. The ZK proof convinces others without revealing input or randomness. The NP statement "my messages are consistent with some (x_i, r_i) and protocol instructions" is reduced to a 3-coloring instance and proven in ZK.

### Key Definitions & Results

- **NP (Non-deterministic Polynomial time)**: A problem is in NP if given a witness w, we can verify (x,w) ∈ R in polynomial time.
- **NP-complete**: A problem R is NP-complete if it is in NP and every NP problem reduces to it in poly-time. A poly-time ZK proof for an NP-complete problem yields ZK proofs for all NP.
- **3-Coloring Relation R_{3-COL}**: (x=(G=(V,E)), w=π) ∈ R_{3-COL} iff π: V → {c_1,c_2,c_3} and for every edge (u,v)∈E, π(u)≠π(v).
- **ZK Protocol for 3-Coloring (one round)**: (1) Prover picks random color permutation φ; computes π'=φ∘π; commits each π'(v) in locked box. (2) Verifier picks random edge (i,j) ∈ E. (3) Prover opens boxes i and j. Verifier accepts iff π'(i) ≠ π'(j).
- **Soundness of 3-coloring ZK**: If graph is not 3-colorable, cheating prover succeeds in one round with Pr ≤ 1/|E|. Over k rounds: ≤ 1/|E|^k.
- **Commitment Scheme (locked box)**: Provides Hiding (committed value not revealed until opening) and Binding (committer cannot change committed value).
- **ZK for all NP**: Since 3-coloring is NP-complete and we have a ZK proof for 3-coloring, for any NP relation R with instance x and witness w, reduce (x,w) to a 3-coloring instance and prove in ZK.
- **Passive-to-Active Compiler**: If each party in an MPC protocol proves in ZK that it follows the protocol correctly (a ZK proof of an NP statement), the protocol becomes secure against malicious adversaries.
- **Passively secure MPC**: An adversary controlling some parties learns nothing beyond their inputs and the output, as long as all parties follow the protocol.
- **Maliciously secure MPC**: Adversary-controlled parties may deviate arbitrarily, but honest parties' inputs remain private and the output is computed correctly.

### Q&A

**Q:** State the 3-coloring problem and explain why having a ZK proof for it is significant for all of NP.

**A:** **3-Coloring**: Given graph G=(V,E), determine if there exists an assignment π: V → {c_1,c_2,c_3} such that for every edge (u,v)∈E, π(u)≠π(v). The 3-coloring problem is **NP-complete**: it is in NP (given π, verify no two adjacent vertices share a color in poly-time) and every NP problem reduces to it in poly-time. **Significance**: A ZK proof system for 3-coloring can be used as a ZK proof system for any NP problem: given any NP instance (x,w), reduce it in poly-time to a 3-coloring instance (x',w'), then run the 3-coloring ZK proof to prove knowledge of w' (which implies knowledge of w). This means ZK proofs exist for ALL NP relations — a foundational result in complexity theory and cryptography.

---

**Q:** Describe the ZK proof for 3-coloring in detail (one round), including what the commitment scheme provides.

**A:** **Setup**: Public graph G=(V,E); prover has 3-coloring π: V→{c_1,c_2,c_3}. **Round 1** (Prover → Verifier): Pick random color permutation φ: {c_1,c_2,c_3} → {c_1,c_2,c_3}. Compute new coloring π'(v) = φ(π(v)) for all v ∈ V. For each vertex v, commit to π'(v) using a commitment scheme: send Com(π'(v)) for all v (the "locked boxes"). **Round 2** (Verifier → Prover): Pick random edge (i,j) ← E uniformly at random. Send (i,j). **Round 3** (Prover → Verifier): Open commitments for vertices i and j only (reveal π'(i), π'(j) and opening information). **Verification**: Check (1) the openings are valid (commitment scheme binding ensures Alice cannot change them), and (2) π'(i) ≠ π'(j). **Commitment scheme properties needed**: **Hiding** — verifier cannot determine π'(v) from Com(π'(v)) before opening; prevents learning the full new coloring. **Binding** — prover cannot change π'(i) or π'(j) after committing; prevents cheating by assigning different colors after seeing the challenge.

---

**Q:** Analyze the soundness and zero-knowledge properties of the 3-coloring ZK protocol.

**A:** **Soundness**: Suppose G is not 3-colorable (or prover doesn't know a valid 3-coloring). In one round, the prover commits values to all vertex boxes before seeing the challenge edge (i,j). If G is not 3-colorable, no assignment can satisfy all edges — so for any committed assignment, at least one edge (i,j) exists where π'(i)=π'(j). The only way the prover succeeds is if she guesses which edge (i,j) the verifier will pick and pre-commits colors that are different specifically for (i,j). Probability of guessing correctly = 1/|E|. Over k rounds: Pr[cheating prover passes all rounds] ≤ (1/|E|)^k — negligible for large k. **Zero-Knowledge**: In each round, the verifier sees: (1) Com(π'(v)) for all v — hiding prevents any color information leaking from these. (2) Two open colors π'(i) and π'(j), which are always distinct (required for acceptance). These are colors under a fresh random permutation φ — since φ is picked uniformly at random per round, the pair (π'(i), π'(j)) is a uniform pair of distinct colors from the 3-color set, completely independent of the original π. A simulator can reproduce this view without knowing π: pick random φ and a random valid coloring just for the known edge (i,j). No information about the original coloring leaks.

---

**Q:** Explain the passive-to-active compiler and how ZK proofs enable it.

**A:** **Passive security (semi-honest)**: All parties follow the protocol, but a coalition of corrupted parties may analyze their inputs, outputs, and messages to try to learn others' secrets. A passively secure protocol guarantees they learn nothing beyond what is derivable from their own inputs and the function output. **Active (malicious) security**: Corrupted parties may deviate arbitrarily from the protocol — send wrong messages, use wrong inputs, etc. **Compiler**: Given passively secure protocol π_f, make it maliciously secure by requiring: each party, after computing its messages for round r, must also provide a ZK proof that those messages are **correctly computed** — i.e., consistent with some private input x_i and randomness r_i as per the protocol instructions. This is an NP statement: "there exist (x_i, r_i) such that my messages match π_f(x_i, r_i, public info)." Using the ZK proof system for 3-coloring (which covers all NP), each party reduces this NP statement to a 3-coloring instance and proves it in ZK. Other parties can verify the proof without learning x_i or r_i. If a malicious party sends incorrect messages, it cannot provide a valid ZK proof, so the other parties detect deviation and abort. This transforms any passively secure protocol into a maliciously secure one.

---

**Q:** What two properties does the commitment scheme (locked box) need in the 3-coloring ZK protocol, and why?

**A:** **(1) Hiding**: Given the commitment Com(m), an adversarial verifier cannot determine m before the opening is revealed. This is needed so that when Alice commits all vertex colors at the start of a round, the verifier cannot learn the full new coloring before choosing the challenge edge. If the verifier could see the colors before picking the edge, the ZK property would fail — it would learn information about all vertices, not just the two revealed in response to the challenge. **(2) Binding**: Once Alice has committed Com(m), she cannot later open the commitment to a different value m' ≠ m. This is needed for **soundness**: if a cheating prover could commit Com(m) and later claim the opened value is m', she could assign the same color to two adjacent vertices i and j in her commitment, but when challenged on edge (i,j), pretend she committed different colors. Binding prevents this — she must open the committed values, and if they are the same color for adjacent vertices, she is caught.

---

## Lecture 59: Course Wrap-Up

### Summary
- This is the final (farewell) lecture summarizing the entire course "Foundations of Cryptography."
- The **fundamental problem** addressed in the course: Secure communication between two parties who share no pre-existing secret, over a public channel — achieving privacy, integrity, and authentication.
- **Two-stage solution**: Stage 1 — Key agreement via public-key cryptography (using number-theoretic hard problems). Stage 2 — Authenticated and private communication via symmetric-key cryptography.
- **Building blocks covered**: PRG (pseudo-random generator), PRF (pseudo-random function), PRP (pseudo-random permutation), SPRP (strong PRP), block ciphers, stream ciphers, MACs, hash functions, public-key encryption, digital signatures.
- **Attack models**: Passive (eavesdropping), Ciphertext-only attack (COA), Chosen-Plaintext Attack (CPA), Chosen-Ciphertext Attack (CCA).
- **Rigorous 3-stage methodology**: (1) Formal definition of security, (2) Algorithmic construction, (3) Formal security proof (reduction-based).
- **Advanced topics beyond the course**: Secure multi-party computation (MPC), homomorphic encryption, functional encryption, non-committing encryption, deniable encryption, leakage-resilient cryptography (defending against side-channel attacks such as power analysis), lightweight cryptography (for resource-constrained environments: RFID, IoT, wireless sensor networks).
- **Leakage-resilient cryptography**: Accounts for side-channel information (e.g., power traces of decryption algorithms) that classical security models do not capture.
- **Lightweight cryptography**: Cryptographic primitives designed for environments with low computational power, requiring smaller key sizes and less computation than standard symmetric (256-bit) or public-key (1024-bit) schemes.
- Recommended textbook: *Introduction to Modern Cryptography* by Katz and Lindell.

### Key Definitions & Results

- **Secure communication problem**: Two parties with no pre-shared information, connected by a public channel, must achieve: (1) Privacy, (2) Integrity, (3) Authentication.
- **Two-stage solution**: Stage 1 (public-key crypto → key agreement); Stage 2 (symmetric-key crypto → authenticated encryption).
- **Attack hierarchy**: COA ⊆ CPA ⊆ CCA (each strictly stronger than the previous).
- **Passive adversary model**: Eavesdrops but does not interfere.
- **Active adversary model**: Can interfere, inject, modify messages.
- **Leakage-Resilient Cryptography**: Designs primitives secure even when adversary observes side-channel information (power consumption, timing, electromagnetic emissions) during execution.
- **Lightweight Cryptography**: Cryptography for resource-constrained environments (IoT, RFID); requires primitives with low computational, memory, and communication overhead.
- **3-Stage Methodology**: (1) Formal definition of what is to be achieved. (2) Construction/Algorithm. (3) Formal security proof (reduction: breaking the construction implies breaking an assumed-hard problem).

### Q&A

**Q:** What is the fundamental problem addressed in this cryptography course, and what is the high-level two-stage solution?

**A:** **Problem**: Two parties (e.g., Sita and Ram) who have never met, share no pre-existing secret, and are connected only by a public (insecure) channel wish to communicate in a way that is simultaneously (1) **private** (only intended parties can read), (2) **integer** (no undetected modifications), and (3) **authentic** (parties can verify each other's identity). **Two-stage solution**: **Stage 1 (Key Agreement via Public-Key Crypto)**: Use number-theoretic hard problems (e.g., RSA, discrete log, Diffie-Hellman) to agree on a shared secret key over the public channel, even though the parties have no pre-shared information. **Stage 2 (Symmetric-Key Authenticated Encryption)**: Use the established key with efficient symmetric-key primitives (PRGs, PRFs, PRPs, block ciphers, MACs) to achieve authenticated private communication. Public-key crypto is used only for key establishment (relatively slow); symmetric-key crypto handles all actual data (fast).

---

**Q:** Describe the three-stage methodology used throughout the course to design and analyze cryptographic primitives.

**A:** The course follows a rigorous three-stage approach for every primitive: **(1) Formal Definition**: Precisely define what security means for the primitive (e.g., IND-CPA, IND-CCA, EUF-CMA for signatures, etc.) using mathematical experiments/games between a challenger and adversary. This stage eliminates ambiguity and establishes exactly what must be proved. **(2) Algorithmic Construction**: Give a concrete algorithmic construction of the primitive (e.g., CBC mode encryption, RSA-OAEP, Schnorr signatures). The construction must be efficient (poly-time). **(3) Formal Security Proof**: Prove, via a security reduction, that the construction satisfies the formal definition. The proof typically shows: if a PPT adversary could break the construction with non-negligible probability, then we could use that adversary to solve a problem assumed to be computationally hard (e.g., factoring, discrete log, AES is a PRP). This reduction-based approach is the gold standard of modern cryptography.

---

**Q:** What are the four attack models studied in this course, arranged from weakest to strongest?

**A:** From weakest to strongest: (1) **Ciphertext-Only Attack (COA)**: Adversary sees only ciphertexts. Minimal power. (2) **Chosen-Plaintext Attack (CPA)**: Adversary adaptively queries an encryption oracle for plaintexts of its choice. Models scenarios where the adversary can influence what gets encrypted (e.g., encrypting predictable messages). Security against CPA (IND-CPA) is the standard baseline for encryption. (3) **Chosen-Ciphertext Attack (CCA)**: Adversary additionally queries a decryption oracle for ciphertexts of its choice (except the challenge ciphertext). Models a very powerful adversary that can probe the decryption process. Security against CCA (IND-CCA) is required for real-world public-key encryption schemes. (4) **Active / Malicious Adversary**: In the MPC setting, adversary-controlled parties may deviate arbitrarily from protocol instructions. This is the strongest model for interactive protocols.

---

**Q:** Name three advanced cryptographic topics beyond the scope of this course and briefly describe each.

**A:** (1) **Secure Multi-Party Computation (MPC)**: A set of n mutually distrusting parties, each with private input x_i, wish to jointly compute a function f(x_1,...,x_n) without revealing their private inputs to each other (beyond what is implied by the output). Combines ideas from zero-knowledge proofs, secret sharing, and interactive protocols. (2) **Leakage-Resilient Cryptography**: Designs cryptographic primitives that remain secure even when the adversary obtains "side-channel" information — for example, the power consumption trace of a decryption device, timing information, or electromagnetic emissions. Classical security models (CPA, CCA) do not account for such physical leakage. (3) **Lightweight Cryptography**: Designs primitives for resource-constrained environments (IoT devices, RFID tags, wireless sensor nodes) where standard key sizes (256-bit symmetric, 1024-bit public-key) and standard algorithms are too computationally expensive. Goals include small circuit area, low power, and low latency while maintaining meaningful security guarantees.

---

**Q:** What is the significance of the statement "3-coloring is NP-complete" for the theory of zero-knowledge proofs?

**A:** 3-coloring being NP-complete means every problem in the complexity class NP can be reduced to 3-coloring in polynomial time. Since we constructed a zero-knowledge proof system for 3-coloring (shown in Lecture 58), for any NP problem R and any instance x with witness w: (1) Reduce (x,w) to a 3-coloring instance (x', w') in poly-time. (2) Run the 3-coloring ZK protocol to prove knowledge of w' (which implies knowledge of w). (3) The protocol is complete, sound, and zero-knowledge. This establishes the sweeping result: **ZK proof systems exist for all problems in NP** (under standard computational hardness assumptions — the binding property of the commitment scheme used requires a hardness assumption). In particular, the passive-to-active MPC compiler is now fully general: any NP statement a party needs to prove (consistency with protocol instructions) can be proven in ZK via 3-coloring.

---

*End of Study Material for Lectures 51–59.*

---

Here is a summary of what was produced:

All 9 lecture files (lec51.txt through lec59.txt) were read and fully processed. The output covers:

- **Lec 51** — Digital Signatures: definition, security experiment (Sig-forge), MAC vs. signature comparison, PKI/certificates, hash-and-sign paradigm, signcryption failure.
- **Lec 52** — RSA Signatures: plain RSA, no-message attack, multiplicative chosen-message attack (probability 1 forgery), RSA-FDH, Random Oracle Model.
- **Lec 53** — Identification Schemes: 3-round commit-challenge-response model, Schnorr ID scheme, eavesdropping analysis, simulation argument, rewinding/forking lemma security proof with Jensen's inequality bound (δ(n)^2 - 1/q).
- **Lec 54** — Fiat-Shamir and TLS/SSL: Fiat-Shamir heuristic converting ID schemes to signatures, Schnorr signature scheme, DSA/ECDSA, SSL handshake and record-layer protocol.
- **Lec 55** — Number Theory: modular arithmetic, square-and-multiply (O(n) multiplications), primality testing (AKS vs. Miller-Rabin), Euclid's GCD, Lame's theorem, Bezout's theorem, Extended Euclidean Algorithm, multiplicative inverses.
- **Lec 56** — Secret Sharing: (n,t) secret sharing definition, additive secret sharing, replicated secret sharing (exponential cost), Shamir's scheme (polynomial-based), Lagrange interpolation, formal privacy proof.
- **Lec 57** — ZK Protocols I: ZK proof system definition (completeness/soundness/ZK), graph isomorphism relation, GI zero-knowledge protocol, analysis of all three properties.
- **Lec 58** — ZK Protocols II: NP-completeness, 3-coloring ZK protocol, commitment scheme (hiding + binding), ZK proofs for all NP, passive-to-active MPC compiler.
- **Lec 59** — Course wrap-up: course summary, two-stage solution, 3-stage methodology, advanced topics (MPC, leakage-resilient crypto, lightweight crypto).