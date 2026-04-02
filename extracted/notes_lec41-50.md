I now have sufficient content for all 10 lectures. Let me write the complete study material:

---

# Foundations of Cryptography — Lectures 41–50: Complete Study Material

---

## Lecture 41: Candidate Cyclic Groups — Elliptic Curves (Part II)

### Summary
- Elliptic curves over a prime field offer an alternative to multiplicative subgroups of Z*_p for instantiating DLog/CDH/DDH-based cryptosystems.
- Best-known DLog algorithm for elliptic curve groups runs in O(2^(n/2)), so 256-bit primes suffice (vs. 2048-bit for Z*_p-based groups).
- A non-singular elliptic curve over R is defined by y² = x³ + ax + b, with 4a³ + 27b² ≠ 0 ensuring three distinct roots.
- The point at infinity O acts as the additive identity.
- Point addition uses geometric rules: drawing a line through two points, finding the third intersection, and reflecting across the x-axis.
- The same addition rules extend to elliptic curves over Z_p (computations are modular, inverses replace divisions).
- If |E| is prime, every non-identity element is a generator (cyclic group of prime order).
- DLog, CDH, DDH problems are directly re-cast in additive notation over elliptic curve groups.
- "Weak" curves to avoid: anomalous curves (|E| = p), supersingular curves (|E| = p+1), and curves with |E| = p^k − 1 for small k.
- NIST recommends P-256 and Curve25519, though trust in NIST recommendations varies by application.

### Key Definitions & Results

- **Non-Singular Elliptic Curve**: The set E of (x, y) satisfying y² = x³ + ax + b (with 4a³ + 27b² ≠ 0) over a field, together with the point at infinity O.
- **Point at Infinity (O)**: The additive identity — P + O = O + P = P for all P ∈ E.
- **Elliptic Curve Point Addition** (three cases):
  - x₁ ≠ x₂: λ = (y₂ − y₁)/(x₂ − x₁); x₃ = λ² − x₁ − x₂; y₃ = λ(x₁ − x₃) − y₁
  - x₁ = x₂, y₁ = −y₂: P + Q = O (they are inverses)
  - P = Q, y₁ ≠ 0 (point doubling): λ = (3x₁² + a)/(2y₁)
- **Elliptic Curve mod p**: All computations are mod p; divisions become multiplications by modular inverses.
- **Hasse Bound**: For any elliptic curve E over Z_p: p + 1 − 2√p ≤ |E| ≤ p + 1 + 2√p.
- **DLog Problem (EC)**: Given g^α (= α·g additively), find α.
- **CDH Problem (EC)**: Given α·g and β·g, compute αβ·g.
- **DDH Problem (EC)**: Distinguish (α·g, β·g, αβ·g) from (α·g, β·g, γ·g).
- **Anomalous Curve**: |E| = p; weak against DLog attacks (MOV-style).
- **Supersingular Curve**: |E| = p + 1; weak via pairing-based reductions.
- **Pairing**: Additional algebraic structure on certain elliptic curve groups enabling advanced primitives (aggregate signatures, functional encryption, etc.) — not covered in depth in this course.

### Q&A

**Q:** Why are elliptic curve groups preferred over multiplicative subgroups of Z*_p for practical cryptography?

**A:** The best-known DLog algorithm for EC groups runs in O(2^(n/2)), so a 256-bit prime gives roughly 2^128 security — matching AES-128. For Z*_p-based groups, sub-exponential algorithms (index calculus) require at least 2048-bit primes to achieve similar security, making EC groups far more efficient.

---

**Q:** Describe the geometric rule for computing P + Q on an elliptic curve when x₁ ≠ x₂. What happens when P = Q?

**A:** When x₁ ≠ x₂, draw the line through P and Q; it meets the curve at a third point R = (x₃, −y₃). Reflect R across the x-axis to get P + Q = (x₃, y₃), where λ = (y₂ − y₁)/(x₂ − x₁), x₃ = λ² − x₁ − x₂, y₃ = λ(x₁ − x₃) − y₁. When P = Q (and y₁ ≠ 0), use the tangent line at P, giving λ = (3x₁² + a)/(2y₁).

---

**Q:** What is the significance of the condition 4a³ + 27b² ≠ 0?

**A:** This ensures the cubic polynomial x³ + ax + b has three distinct roots, making the curve non-singular (no cusps or self-intersections). Singular curves are cryptographically weak because their group structure degenerates.

---

**Q:** Name three classes of elliptic curves that are cryptographically weak and explain why.

**A:** (1) Anomalous curves (|E| = p): the DLog problem reduces to a simpler problem over Z_p. (2) Supersingular curves (|E| = p + 1): the Weil pairing maps the DLog problem to a finite field where sub-exponential algorithms apply. (3) Curves with |E| = p^k − 1 for small k: similar pairing-based attacks apply. All three have polynomial or sub-exponential DLog algorithms.

---

**Q:** Why might a government distrust NIST-recommended elliptic curves?

**A:** NIST curves (e.g., P-256, Curve25519) have been analyzed by NIST, which claims no polynomial-time DLog attacks exist. However, governments fear that NIST may have undisclosed knowledge of weaknesses (backdoors or specific parameter choices that benefit a state actor). For critical applications, they may prefer to analyze and adopt independently generated curves.

---

## Lecture 42: Cryptographic Applications of the Discrete Log Assumption

### Summary
- DLog assumption enables constructions with standard-model security proofs (no random oracle needed).
- A collision-resistant compression function H_DL(α, β) = g^α · h^β is constructed using a trusted-setup element h whose DLog is unknown.
- Finding a collision for H_DL is equivalent to finding two distinct representations of the same group element, which implies computing DLog_g(h).
- Pedersen commitment scheme: commit to message α ∈ Z_q using random β ∈ Z_q as Com(α, β) = g^α · h^β.
- Pedersen is computationally binding (under DLog assumption) and perfectly hiding (information-theoretically).
- Pedersen commitment is linearly homomorphic: operations on commitments yield commitments of linear combinations of messages.
- Representations: any group element u has exactly q representations (α, β) with u = g^α · h^β.
- Two distinct representations of the same element reveal DLog_g(h).
- Merkle-Damgård uses a fixed-length compression function; H_DL is a candidate for that role.

### Key Definitions & Results

- **DLog Assumption**: No PPT algorithm can solve the DLog challenge except with negligible probability.
- **Representation of u relative to (g, h)**: A pair (α, β) ∈ Z_q × Z_q such that u = g^α · h^β. Every element has exactly q representations.
- **Key Fact**: Given two distinct representations (α, β) ≠ (α', β') of the same u, one can compute DLog_g(h) = (α − α') · (β' − β)^{−1} mod q.
- **H_DL Construction**: H_DL(α, β) = g^α · h^β. This is a collision-resistant compression function under the DLog assumption.
- **Collision Resistance of H_DL**: Proven by reduction — a collision finder for H_DL implies a DLog solver.
- **Pedersen Commitment Scheme**:
  - Public setup: cyclic group G, generator g, random h = g^x (x unknown).
  - Message space: Z_q; Randomness space: Z_q.
  - Commit: PedCom(α, β) = g^α · h^β.
  - Open: reveal (α', β'); receiver checks g^α' · h^β' = commitment.
- **Binding Property of Pedersen**: Equivalent to collision resistance of H_DL; proven under DLog assumption.
- **Perfect Hiding of Pedersen**: For any fixed commitment C, every message α has exactly one β that explains C; so every message is equally likely — holds even against computationally unbounded adversaries.
- **Linear Homomorphism**: PedCom(α₁, β₁)^{c₁} · PedCom(α₂, β₂)^{c₂} = PedCom(c₁α₁ + c₂α₂, c₁β₁ + c₂β₂).

### Q&A

**Q:** Prove that finding a collision for H_DL implies computing the DLog of h.

**A:** Suppose (α, β) ≠ (α', β') with g^α h^β = g^{α'} h^{β'}. Then g^{α−α'} = h^{β'−β}. Since the representations are distinct, (β'−β) ≠ 0 (if it were 0, then α = α', contradicting distinctness). Compute Δ = (β'−β)^{−1} mod q. Then DLog_g(h) = (α − α') · Δ mod q.

---

**Q:** Why is Pedersen commitment perfectly hiding but only computationally binding?

**A:** **Perfectly hiding**: For any fixed commitment C = g^α h^β, every possible message m ∈ Z_q has exactly one β_m such that C = g^m h^{β_m}. Since β is chosen uniformly, the commitment reveals no information about which m was committed — even to an unbounded adversary. **Computationally binding**: Opening a commitment in two ways (α, β) and (α', β') with the same C yields DLog_g(h), contradicting the DLog assumption. An unbounded adversary could compute DLog and thus break binding; hence binding is only computational.

---

**Q:** What is the trusted setup requirement for H_DL and Pedersen? Why is it necessary?

**A:** Both require a uniformly random group element h whose discrete log DLog_g(h) is unknown to all parties. If the setup entity knows DLog_g(h) = x, it can trivially break binding: given a commitment C = g^α h^β, it can find (α', β') with α' ≠ α such that g^{α'} h^{β'} = C, since h^β = g^{xβ} allows arbitrary re-parameterization. The security proofs assume this value is chosen honestly.

---

**Q:** Explain the homomorphic property of Pedersen commitments and give one cryptographic application.

**A:** Given C_1 = PedCom(α₁, β₁) and C_2 = PedCom(α₂, β₂), and public constants c₁, c₂: C_1^{c₁} · C_2^{c₂} = g^{c₁α₁ + c₂α₂} h^{c₁β₁ + c₂β₂} = PedCom(c₁α₁ + c₂α₂, c₁β₁ + c₂β₂). This allows computing a commitment to any linear combination of committed values without knowing the underlying values. Application: **secure multi-party computation**, where parties compute on committed inputs without revealing them.

---

**Q:** What is the formal structure of the hiding experiment for a commitment scheme, and what bound does Pedersen achieve?

**A:** The hiding experiment: adversary picks (m₀, m₁); challenger commits to m_b for random b; adversary outputs b'. The scheme is hiding if Pr[b' = b] ≤ 1/2 + negl. Pedersen achieves Pr[b' = b] = exactly 1/2, even for unbounded adversaries — perfect hiding.

---

## Lecture 43: Public Key Encryption — Syntax and Security Notions

### Summary
- Diffie-Hellman key exchange requires both parties online; this limitation motivates public key encryption.
- A public key cryptosystem has three algorithms: KeyGen (randomized), Enc (randomized, uses pk), Dec (deterministic, uses sk).
- Correctness: Dec(sk, Enc(pk, m)) = m with high probability (small error allowed due to probabilistic key generation).
- In the public key world, the adversary always has pk, so it has implicit access to an encryption oracle.
- This implies COA security = single-message CPA security = multi-message CPA security in the public key world.
- The public key setting makes COA and CPA equivalent (unlike in symmetric key setting).
- Perfectly secure public key encryption is impossible: an unbounded adversary can brute-force over all encryption randomness.
- Advantages of PKE: no prior key sharing, single key pair for all senders, asynchronous encryption (receiver need not be online).

### Key Definitions & Results

- **Public Key Encryption Scheme (PKE)**: A triple (KeyGen, Enc, Dec):
  - KeyGen() → (pk, sk) [randomized]
  - Enc(pk, m) → c [randomized]
  - Dec(sk, c) → m [deterministic]
- **Correctness**: For all (pk, sk) ← KeyGen(), for all m: Dec(sk, Enc(pk, m)) = m with high probability.
- **COA Indistinguishability Experiment** PubK^{coa}_{A,Π}: Challenger runs KeyGen, gives pk to A; A submits (m₀, m₁); challenger encrypts m_b; A outputs b'. A wins if b' = b.
- **COA Security (PKE)**: Pr[A wins] ≤ 1/2 + negl for all PPT A.
- **Key insight**: Since pk is public, adversary can run Enc itself → implicit encryption oracle → COA ≡ single-message CPA in PKE.
- **Multi-message CPA Security**: A submits vectors (M₀, M₁) of equal-length message pairs; challenger encrypts all of M_b; A wins if it identifies b. Proven equivalent to single-message CPA security in PKE setting.
- **Equivalence in PKE**: COA security ≡ single-message CPA security ≡ multi-message CPA security.
- **Impossibility of Perfect Secrecy in PKE**: An unbounded adversary, knowing pk and Enc, can enumerate all possible randomness r and check if Enc(pk, m₀; r) = c*. If yes, the ciphertext is an encryption of m₀; otherwise m₁. Success probability = 1.

### Q&A

**Q:** Why are COA security, single-message CPA security, and multi-message CPA security all equivalent in the public key setting, unlike in the symmetric key setting?

**A:** In PKE, pk is public and the encryption algorithm is public. So any adversary in a COA experiment can already encrypt any message of its choice using pk — it has implicit encryption oracle access without needing the challenger to provide it. This makes COA indistinguishable from CPA in the PKE setting. In symmetric key encryption, the key k is secret; providing an encryption oracle fundamentally changes the adversary's power, so COA ≠ CPA.

---

**Q:** Why is perfectly secure public key encryption impossible?

**A:** A computationally unbounded adversary knows pk, and the algorithm Enc. Given the challenge ciphertext c* encrypting m_b (where the adversary chose m₀ and m₁), it can try all possible random coins r and check if Enc(pk, m₀; r) = c*. If yes, b = 0; otherwise b = 1. Since the domain of randomness is finite and the adversary is unbounded, it succeeds with probability 1. No PKE scheme can prevent this.

---

**Q:** What is the correctness requirement for a PKE scheme, and why is a small error probability allowed (unlike in symmetric key encryption)?

**A:** Correctness requires Dec(sk, Enc(pk, m)) = m with high probability over the randomness of KeyGen and Enc. A small error is allowed because the key generation algorithm is probabilistic — there may be rare (pk, sk) pairs that are "inconsistent" and fail decryption. In symmetric key encryption, the same key is used for both operations, so there is no such mismatch.

---

**Q:** State the COA indistinguishability experiment for public key encryption.

**A:** Experiment PubK^{coa}_{A,Π}(n): (1) Run (pk, sk) ← KeyGen(1^n); give pk to A. (2) A outputs (m₀, m₁) with |m₀| = |m₁|. (3) Challenger picks b ← {0,1}, computes c* ← Enc(pk, m_b), gives c* to A. (4) A outputs b'. Output = 1 iff b' = b. Security: Pr[output = 1] ≤ 1/2 + negl(n) for all PPT A.

---

**Q:** What are the two main advantages of public key cryptosystems over symmetric key systems?

**A:** (1) **No prior key agreement**: The receiver publishes pk once; any sender can encrypt without interactive setup. The receiver need not be online. (2) **Single key pair for all senders**: A receiver needs only one (pk, sk) pair, regardless of how many senders it communicates with, rather than maintaining a separate shared secret with each party.

---

## Lecture 44: El Gamal Public Key Encryption Scheme

### Summary
- El Gamal is a CPA-secure PKE scheme derived from the Diffie-Hellman key exchange protocol.
- Key insight: the receiver's DH contribution g^α becomes its public key; senders complete the DH exchange on the fly.
- Ciphertext = (g^β, m · g^{αβ}); first component is the sender's DH contribution, second is the masked message.
- Security proof uses a hybrid argument: a symmetric-key variant of El Gamal is shown to be perfectly secure; the actual scheme is computationally indistinguishable from it under the DDH assumption.
- El Gamal is COA/CPA-secure if DDH holds.
- El Gamal is multiplicatively homomorphic: multiplying two ciphertexts yields a ciphertext of the product of plaintexts.
- Implementation considerations: message space is a group element; hybrid encryption (using a KDF) is the practical solution.
- Sharing public parameters (group, generator) across multiple receivers is safe for El Gamal.

### Key Definitions & Results

- **El Gamal PKE**:
  - Message space, ciphertext space: G (cyclic group of order q); Secret key space: Z_q.
  - **KeyGen**: α ← Z_q; sk = α, pk = g^α.
  - **Enc(pk, m)**: β ← Z_q; c₁ = g^β; c₂ = m · pk^β = m · g^{αβ}; output (c₁, c₂).
  - **Dec(sk, (c₁, c₂))**: compute k = c₁^α = g^{αβ}; output c₂ · k^{−1} = m.
- **Correctness**: c₂ · (c₁^α)^{−1} = m · g^{αβ} · g^{−αβ} = m. ✓
- **Private-key variant (Π̃)**: Key k ← G (random); c₁ = g^β (filler), c₂ = m · k. This is perfectly secure (identical to one-time pad over G).
- **COA Security of El Gamal**: Proven under DDH assumption.
  - Reduction: a COA attacker on El Gamal is used to build a DDH distinguisher.
  - When DDH triplet is (g^α, g^β, g^{αβ}): adversary sees real El Gamal encryption.
  - When triplet is (g^α, g^β, g^γ) (random): adversary sees the perfectly secure private-key variant.
  - DDH assumption → two distributions computationally indistinguishable → El Gamal COA secure.
- **Advantage bound**: Adv_{El Gamal}(A) ≤ 2 · Adv_{DDH}(A_DDH).
- **Multiplicative Homomorphism**: Given Enc(m) = (c_{m,1}, c_{m,2}) and Enc(m') = (c_{m',1}, c_{m',2}):
  - (c_{m,1} · c_{m',1}, c_{m,2} · c_{m',2}) is a valid encryption of m · m' under randomness β₁ + β₂.
- **Hybrid Encryption with El Gamal**: Send only g^β (not a full El Gamal ciphertext of a random key); derive symmetric key k = KDF(g^{αβ}); use k to encrypt the actual message with a symmetric cipher.

### Q&A

**Q:** Describe the El Gamal encryption and decryption steps in a multiplicative cyclic group.

**A:** **Enc(pk = g^α, m)**: Pick random β ∈ Z_q; output ciphertext (c₁, c₂) = (g^β, m · (g^α)^β) = (g^β, m · g^{αβ}). **Dec(sk = α, (c₁, c₂))**: Compute k = c₁^α = g^{αβ}; output c₂ · k^{−1} = m · g^{αβ} · g^{−αβ} = m.

---

**Q:** Sketch the formal proof that El Gamal is COA-secure under the DDH assumption.

**A:** Suppose adversary A_EG wins the COA game with non-negligible advantage ε. Build a DDH distinguisher A_DDH: given (u, v, w) (challenge triplet), set pk = u; for A_EG's challenge messages (m₀, m₁), pick b ← {0,1}, set c* = (v, m_b · w); give c* to A_EG. If A_EG outputs b' = b, output "DH triplet". If (u, v, w) is a DH triplet (w = g^{αβ}), then c* looks like a real El Gamal ciphertext → A_EG wins with probability 1/2 + ε. If (u, v, w) is random (w = g^γ), c* is distributed as in the perfectly secure private-key variant → A_EG wins with probability exactly 1/2. Distinguishing advantage = ε, contradicting DDH assumption.

---

**Q:** Prove that the private-key variant of El Gamal (where the key k is uniformly random from G) is perfectly secure.

**A:** In the private-key variant, c₂ = m · k where k ← G uniformly. For any fixed ciphertext (c₁, c₂) and any message m₀, the probability that c₂ = m₀ · k equals the probability that k = c₂ · m₀^{−1} = 1/|G|. The same holds for any other message m₁. So Pr[c₂ = m₀ · k] = Pr[c₂ = m₁ · k] = 1/|G|. The adversary cannot distinguish which message was encrypted — this holds even for unbounded adversaries.

---

**Q:** Demonstrate the multiplicative homomorphism of El Gamal and explain a consequence.

**A:** Given Enc(m) = (g^{β₁}, m · g^{αβ₁}) and Enc(m') = (g^{β₂}, m' · g^{αβ₂}), multiply component-wise: (g^{β₁+β₂}, m · m' · g^{α(β₁+β₂)}). This is a valid El Gamal encryption of m · m' under randomness β₁ + β₂. Consequence: El Gamal is **malleable** — a CCA attacker can multiply the second component by a known constant c to get an encryption of c · m, then query the decryption oracle to learn c · m_b and recover m_b. Hence El Gamal is not CCA-secure.

---

**Q:** Why is sharing public parameters safe for El Gamal but not for RSA?

**A:** In El Gamal, security depends on the DH problem in the group, not on any secret structure of the group itself. Multiple users can share the same cyclic group and generator, each using their own (pk, sk) pair — this introduces no additional attack surface. In RSA, sharing the modulus N between users would allow attacks because if two users share N but have different exponents e₁, e₂ with gcd(e₁, e₂) = 1, an attacker can recover the plaintext encrypted to both.

---

## Lecture 45: RSA Assumption

### Summary
- Z*_N is the multiplicative group of integers mod N coprime to N; its order is φ(N).
- φ(N) = (p−1)(q−1) when N = pq for distinct primes p, q (Euler's Totient Function).
- Fermat's Little Theorem: a^{φ(N)} ≡ 1 (mod N) for a ∈ Z*_N; exponent reduction: a^x ≡ a^{x mod φ(N)} (mod N).
- RSA permutation: f_e(x) = x^e mod N (forward); f_d(y) = y^d mod N (inverse); f_d ∘ f_e = identity.
- Factoring Assumption: given N = pq (large random primes), factoring N is computationally infeasible.
- RSA Assumption: given (N, e, y) where y ← Z*_N, finding x such that x^e ≡ y (mod N) (the e-th root) is infeasible without knowing d or the factorization.
- RSA assumption implies Factoring assumption (contrapositive: if factoring is easy, RSA is easy). The converse is open.
- RSA Trapdoor Permutation: pk = (N, e) enables one-way evaluation; sk = (N, d) is the trapdoor for inversion.
- The discrete log function cannot be directly viewed as a trapdoor permutation (no known efficient inversion trapdoor).

### Key Definitions & Results

- **Z*_N**: {b ∈ {1,...,N−1} : gcd(b, N) = 1}; forms a group under multiplication mod N.
- **Euler's Totient Function φ(N)**: |Z*_N|. φ(p) = p−1 (prime p); φ(pq) = (p−1)(q−1).
- **Fermat's Little Theorem**: For prime p and a not divisible by p: a^{p−1} ≡ 1 (mod p).
- **Euler's Theorem**: For a ∈ Z*_N: a^{φ(N)} ≡ 1 (mod N).
- **Corollary**: a^x ≡ a^{x mod φ(N)} (mod N) for any a ∈ Z*_N.
- **RSA Permutation**: With e coprime to φ(N), d = e^{−1} mod φ(N):
  - f_e(x) = x^e mod N; f_d(y) = y^d mod N.
  - f_d(f_e(x)) = x: proven using Euler's theorem (e·d ≡ 1 mod φ(N)).
  - f_e is a bijection on Z*_N.
- **GenModulus Algorithm**: Picks random n-bit primes p, q; outputs (N, p, q) where N = pq.
- **Factoring Assumption**: For all PPT A: Pr[A(N) = (p,q)] ≤ negl(n).
- **GenRSA Algorithm**: Runs GenModulus, computes φ(N), picks e coprime to φ(N), computes d = e^{−1} mod φ(N).
- **RSA Assumption**: For all PPT A: Pr[A(N, e, y) = x : x^e = y mod N] ≤ negl(n) when y ← Z*_N.
- **RSA implies Factoring** (but not the converse): If factoring is easy → φ(N) computable → d computable → RSA easy.
- **RSA Trapdoor Permutation Scheme**: pk = (N, e); sk = (N, d); satisfies correctness and one-wayness under RSA assumption.
- **DLog vs RSA Trapdoor**: Discrete log g^x has no known efficient inverse with a "trapdoor"; RSA has d as an explicit inversion trapdoor.

### Q&A

**Q:** State and prove that the RSA permutation f_e is indeed a bijection on Z*_N.

**A:** Take any x₁, x₂ ∈ Z*_N with f_e(x₁) = f_e(x₂), i.e., x₁^e ≡ x₂^e (mod N). Raise both sides to d: x₁^{ed} ≡ x₂^{ed} (mod N). By Euler's theorem, x^{ed} ≡ x^{ed mod φ(N)} = x^1 = x (mod N). So x₁ ≡ x₂ (mod N), hence x₁ = x₂. Since f_e is an injection from a finite set to itself, it is a bijection (permutation).

---

**Q:** Prove that f_d is the inverse of f_e, i.e., f_d(f_e(x)) = x for all x ∈ Z*_N.

**A:** f_d(f_e(x)) = (x^e)^d mod N = x^{ed} mod N. Since e·d ≡ 1 (mod φ(N)), we can write ed = k·φ(N) + 1. Then x^{ed} = x^{k·φ(N)+1} = (x^{φ(N)})^k · x. By Euler's theorem, x^{φ(N)} ≡ 1 (mod N), so x^{ed} ≡ 1^k · x = x (mod N).

---

**Q:** What is the relationship between the Factoring Assumption and the RSA Assumption? Is either direction provable?

**A:** RSA Assumption ⟹ Factoring Assumption (contrapositively: if factoring is easy, one can compute φ(N) = (p−1)(q−1), then d = e^{−1} mod φ(N), then e-th roots as y^d mod N, breaking RSA). The converse — Factoring Assumption ⟹ RSA Assumption — is an open problem. There may exist ways to compute e-th roots mod N without factoring N, making the RSA assumption stronger than the factoring assumption.

---

**Q:** Why is the RSA Assumption considered stronger than the Factoring Assumption?

**A:** The RSA problem (computing e-th roots mod N) might be solvable without factoring N. Factoring N is only one way to solve RSA. If some other algorithm efficiently computes e-th roots without recovering the factorization, then factoring could still be hard while RSA is easy. Hence assuming RSA is hard is a stronger assumption than assuming factoring is hard.

---

**Q:** How is the RSA trapdoor permutation used as a building block for a key exchange protocol?

**A:** Using the generic construction for trapdoor permutation-based key agreement: the sender picks a random x ∈ Z*_N, computes y = f_e(x) = x^e mod N, and sends y to the receiver. The receiver, knowing the trapdoor d, computes x = f_d(y) = y^d mod N. Both share x as the common key. An eavesdropper sees only y and (N, e) but cannot compute x without the trapdoor, under the RSA assumption. This provides "weak" secrecy.

---

## Lecture 46: RSA Public Key Cryptosystem

### Summary
- Plain RSA cipher: Enc(pk, m) = m^e mod N; Dec(sk, c) = c^d mod N. Deterministic; not CPA-secure.
- Security argument "RSA-hardness implies confidentiality" is flawed: RSA assumption requires random m, but real messages may not be; and determinism rules out CPA security.
- Attack 1 (Small message, small e): If m < N^{1/e}, then m^e < N so c = m^e as an integer; take e-th integer root of c to recover m.
- Attack 2 (Broadcast attack via CRT): If the same m is encrypted with the same e to 3 receivers with coprime moduli, CRT recovers m^e as an integer, then take integer e-th root.
- Padded RSA: Append l random bits and a 0-bit to m before encrypting; reserves l bits for randomness, leaving n−l−1 bits for plaintext. Brute-force takes O(2^l) — so l must be large.
- RSA function is valid even for x ∈ Z_N (not just Z*_N): proven using Fermat's Little Theorem and CRT on the factorization N = pq.
- Chinese Remainder Theorem (CRT) enables fast RSA: perform exponentiation mod p and mod q separately (roughly 8x speedup) and combine.

### Key Definitions & Results

- **Plain RSA Cipher**:
  - KeyGen: (N, e) as pk; (N, d) as sk.
  - Enc(pk, m): m ∈ Z*_N; output c = m^e mod N.
  - Dec(sk, c): output c^d mod N.
- **Security Flaws of Plain RSA**:
  1. Not CPA-secure (deterministic encryption).
  2. RSA assumption requires random m; real plaintexts may be structured/short.
- **Attack 1 — Small Exponent Attack**: If e = 3 and m < N^{1/3}, then m^3 < N, so c = m^3 exactly (no modular reduction). Recover m = c^{1/3} via integer cube root.
- **Attack 2 — Broadcast Attack**: Same m encrypted with e = 3 to 3 receivers (moduli N₁, N₂, N₃ pairwise coprime). By CRT, recover m^3 mod (N₁N₂N₃) = m^3 as integer. Then take integer cube root.
- **Chinese Remainder Theorem (CRT)**: If gcd(N₁, N₂) = 1 and x ≡ c₁ (mod N₁), x ≡ c₂ (mod N₂), then there is a unique x mod N₁N₂ satisfying both.
- **Padded RSA**: Format: [0 | m (n−l−1 bits) | r (l bits)]; treat as m̂ ∈ Z*_N; c = m̂^e mod N. Dec: compute c^d mod N = m̂; strip r.
- **Correctness for Z_N (not just Z*_N)**: For N = pq, e·d ≡ 1 (mod φ(N)), and any x ∈ Z_N: x^{ed} ≡ x (mod N). Proof: show x^{ed} − x ≡ 0 (mod p) and mod q separately using Fermat's Little Theorem and CRT.
- **CRT Speedup for RSA Decryption**: Compute c^d mod p and c^d mod q separately (using d_p = d mod (p−1) and d_q = d mod (q−1) via Fermat), then combine via CRT. Reduces exponentiation from modulus of size n to size n/2 for each, roughly 4x improvement per component, 8x total.
- **GenRSA Algorithm**: Outputs (N, p, q, e, d).

### Q&A

**Q:** Explain why plain RSA is not CPA-secure. Name two additional attacks possible even under "all-or-nothing" security.

**A:** Plain RSA is deterministic — encrypting the same message twice gives the same ciphertext. This immediately violates CPA security (the attacker can just encrypt m₀ and m₁ itself and compare). Two additional attacks: (1) **Small exponent attack**: if e = 3 and m < N^{1/3}, then c = m^3 as an integer; take the integer cube root. (2) **Broadcast attack**: same m encrypted to 3 receivers with e = 3; use CRT to recover m^3, then take integer cube root.

---

**Q:** Prove that x^{ed} ≡ x (mod N) for all x ∈ Z_N (not just Z*_N), where N = pq and ed ≡ 1 (mod φ(N)).

**A:** Write ed = k(p−1)(q−1) + 1. **Mod p**: If p | x, then p | x^{ed} and p | x, so p | (x^{ed} − x). If p ∤ x, Fermat gives x^{p−1} ≡ 1 (mod p), so x^{ed} = x^{k(p−1)(q−1)+1} = (x^{p−1})^{k(q−1)} · x ≡ 1^{k(q−1)} · x = x (mod p). **Mod q**: symmetrically, q | (x^{ed} − x). Since p and q are distinct primes, N = pq | (x^{ed} − x), giving x^{ed} ≡ x (mod N).

---

**Q:** Describe the broadcast attack on RSA and the mathematical tool used to execute it.

**A:** If message m is encrypted with exponent e = 3 to n = 3 receivers with pairwise coprime moduli N₁, N₂, N₃, the attacker sees c₁ = m^3 mod N₁, c₂ = m^3 mod N₂, c₃ = m^3 mod N₃. By the **Chinese Remainder Theorem**, since N₁, N₂, N₃ are pairwise coprime and m^3 < N₁N₂N₃ (since m ∈ Z*_{N_i} for each i), the attacker recovers M = m^3 exactly as an integer. Computing the integer cube root of M yields m in polynomial time.

---

**Q:** How does the CRT speedup work for RSA decryption?

**A:** Since N = pq, computing c^d mod N is equivalent (by CRT) to computing c^d mod p and c^d mod q separately. Using Fermat, d_p = d mod (p−1) and d_q = d mod (q−1). Then c^d mod p = c^{d_p} mod p and c^d mod q = c^{d_q} mod q — each over a modulus of ~n/2 bits. The results are combined via CRT. Since exponentiation over l-bit modulus costs ~l^3, we save a factor of (n/2)^3 × 2 vs n^3, giving roughly 4× improvement per exponentiation and ~8× overall speedup.

---

**Q:** What is the padded RSA scheme, and what is its weakness?

**A:** In padded RSA with parameter l, the sender formats the message as [0 | m (n−l−1 bits) | r (l bits)] where r is uniform random. This is treated as m̂ ∈ Z_N and c = m̂^e mod N. Decryption recovers m̂, strips r, and outputs m. **Weakness**: the padding uses l bits of randomness, so brute-forcing r requires O(2^l) operations. If l is too small (e.g., O(log n)), the attack is polynomial. If l is large (giving security), the plaintext space shrinks to n−l−1 bits. No formal security proof exists for most practical standards.

---

## Lecture 47: Hybrid Public Key Cryptosystem

### Summary
- Public key encryption is computationally expensive (modular exponentiations) and has restricted message space (group elements); symmetric encryption is fast but requires key agreement.
- Hybrid encryption combines both: PKE to establish a shared key, symmetric cipher to encrypt actual data.
- Naïve hybrid (encrypt random group element m̃ then derive key) is an overkill; just send g^β and derive k = KDF(g^{αβ}).
- Key Encapsulation Mechanism (KEM): a three-algorithm primitive (KeyGen, Encaps, Decaps) that generates a random key and its encapsulation without encrypting a plaintext.
- Data Encapsulation Mechanism (DEM): the symmetric encryption part.
- KEM/DEM framework: Overall ciphertext = (c, c') where c = Encaps(pk) encapsulates k, and c' = Enc_sym(k, m).
- Theorem: COA-secure KEM + COA-secure symmetric cipher → CPA-secure hybrid PKE. Proven via hybrid argument.
- CDH-based KEM in random oracle model: security from CDH assumption + H modeled as random oracle.
- DDH-based KEM in standard model: security from DDH assumption + H is a "smooth" hash function.

### Key Definitions & Results

- **Key Encapsulation Mechanism (KEM)**: (KeyGen, Encaps, Decaps):
  - KeyGen() → (pk, sk).
  - Encaps(pk) → (k, c): generates key k ∈ K and its encapsulation c — takes NO plaintext input.
  - Decaps(sk, c) → k: recovers the encapsulated key.
- **Data Encapsulation Mechanism (DEM)**: a symmetric encryption scheme (here used as part of hybrid PKE).
- **KEM/DEM Hybrid Encryption**:
  - **KeyGen**: Run KEM's KeyGen → (pk, sk).
  - **Enc(pk, m)**: (k, c) ← Encaps(pk); c' ← Enc_sym(k, m); output (c, c').
  - **Dec(sk, (c, c'))**: k ← Decaps(sk, c); output Dec_sym(k, c').
- **COA Security of KEM** (= CPA security in public key world): Experiment where challenger runs Encaps to get (c, k); prepares challenge (c, k̂) where k̂ = k (b=1) or k̂ ← K randomly (b=0); adversary must distinguish. Scheme is COA-secure if Pr[A wins] ≤ 1/2 + negl.
- **Main Theorem**: If KEM is COA-secure and DEM (symmetric cipher) is COA-secure, then hybrid encryption is CPA-secure.
  - Proof via hybrid argument: H₀ (m₀ encrypted with real k) → H₀' (m₀ encrypted with random k) → H₁' (m₁ encrypted with random k) → H₁ (m₁ encrypted with real k).
  - H₀ ≈ H₀': from COA security of KEM.
  - H₀' ≈ H₁': from COA security of symmetric cipher.
  - H₁' ≈ H₁: from COA security of KEM.
  - By triangle inequality, H₀ ≈ H₁.
- **CDH-based KEM** (random oracle model): sk = α, pk = g^α; Encaps: pick β, c = g^β, k = H(pk^β) = H(g^{αβ}); Decaps: k = H(c^α). Secure under CDH + random oracle.
- **DDH-based KEM** (standard model): Same construction; secure under DDH + H is a "smooth" (nearly uniform) hash. No random oracle needed.

### Q&A

**Q:** Why is the naïve approach of "encrypt a random group element and derive a symmetric key" an overkill in hybrid El Gamal?

**A:** In the naïve approach, the sender picks m̃ ← G, encrypts it using El Gamal (producing c₁ = g^β and c₂ = m̃ · g^{αβ}), then derives k = KDF(m̃). But c₂ is redundant — the sender only needs to send g^β, since both parties can derive g^{αβ} from g^β (sender) and α (receiver). The shared key is k = KDF(g^{αβ}), saving one group element in the ciphertext and eliminating the need to pick and encrypt m̃.

---

**Q:** Define a Key Encapsulation Mechanism (KEM) and explain how it differs from regular public key encryption.

**A:** A KEM has three algorithms: KeyGen → (pk, sk); Encaps(pk) → (k, c) where k is a symmetric key and c is its encapsulation; Decaps(sk, c) → k. Unlike PKE, Encaps does NOT take a plaintext message — it internally generates a fresh random key k and outputs both the key and its encapsulation. The "ciphertext" c of a KEM is not decrypted to a message; it is decapsulated to recover a symmetric key.

---

**Q:** State and prove the main theorem: COA-secure KEM + COA-secure symmetric cipher → CPA-secure hybrid PKE.

**A:** Let H₀ be the experiment where m₀ is encrypted with k (real encapsulated key), and H₁ where m₁ is encrypted with k. Define H₀' = m₀ encrypted with uniform random k', and H₁' = m₁ encrypted with uniform random k'. By COA security of KEM: |Pr[A outputs 0 in H₀] − Pr[A outputs 0 in H₀']| ≤ negl (since switching k to random k' is detectable only if adversary breaks KEM). By COA security of symmetric cipher: |Pr[A outputs 0 in H₀'] − Pr[A outputs 0 in H₁']| ≤ negl (since the rest of the view, including pk and c, is identically distributed; the only change is m₀ vs m₁ encrypted with a random key). By COA security of KEM again: H₁' ≈ H₁. By triangle inequality, |Pr[A outputs 0 in H₀] − Pr[A outputs 0 in H₁]| ≤ 3·negl = negl.

---

**Q:** What security assumption is needed for the DH-based KEM in the standard model vs. the random oracle model?

**A:** In the **random oracle model**: CDH assumption suffices (H is modeled as a truly random function; the adversary cannot compute g^{αβ} and thus cannot query H at the right input). In the **standard model**: DDH assumption is required (DDH guarantees that g^{αβ} is computationally indistinguishable from a random group element, so k = H(g^{αβ}) is pseudorandom as long as H distributes elements nearly uniformly). Stronger assumption (DDH) trades for weaker requirement on H (no random oracle).

---

**Q:** Describe the COA security experiment for a KEM.

**A:** Experiment: (1) Challenger runs KeyGen → (pk, sk); runs Encaps(pk) → (k, c). (2) Challenger picks b ← {0,1}; if b=1, set k̂ = k; if b=0, set k̂ ← K uniformly. (3) Give (pk, c, k̂) to A; A outputs b'. A wins if b' = b. KEM is COA-secure if Pr[A wins] ≤ 1/2 + negl. Note: since pk is given, A has implicit encapsulation oracle access.

---

## Lecture 48: CCA Secure Public Key Ciphers

### Summary
- Active adversaries (CCA model) can read, modify, insert, delete, and reorder ciphertexts — more dangerous in PKE than in symmetric key because anyone can compute ciphertexts using pk.
- Three real-world CCA attack motivations: (1) password oracle (bank reveals "incorrect password"), (2) email reply leaks decrypted content, (3) auction malleability (Charlie doubles Bob's bid).
- Malleability is the key property: if you can produce Enc(m') from Enc(m) without knowing m, the scheme is malleable and cannot be CCA-secure.
- CCA security experiment: adversary gets pk, pre-challenge and post-challenge decryption oracle access (except not for the challenge ciphertext c*).
- Single-message and multi-message CCA security are equivalent in the public key setting.
- CCA security for KEM: adversary gets decapsulation oracle (except for the challenge encapsulation c).
- Theorem: CCA-secure KEM + CCA-secure symmetric cipher → CCA-secure hybrid PKE.
- Counter mode is CPA-secure but NOT CCA-secure; using it in a hybrid scheme can create malleability.

### Key Definitions & Results

- **Passive Adversary (PKE)**: Reads ciphertexts only.
- **Active Adversary (PKE)**: Reads, modifies, inserts, deletes, reorders ciphertexts; can send arbitrary ciphertexts to receiver.
- **Malleability**: Given Enc(pk, m), the ability to produce Enc(pk, m') for some related m' (without knowing m) is a malleability attack. Malleable → not CCA-secure.
- **CCA Indistinguishability Experiment** PubK^{cca}_{A,Π}(n):
  1. (pk, sk) ← KeyGen; give pk to A.
  2. A makes pre-challenge decryption oracle queries.
  3. A submits (m₀, m₁); challenger computes c* ← Enc(pk, m_b).
  4. A makes post-challenge decryption oracle queries — **except c***.
  5. A outputs b'. Wins if b' = b.
  - Security: Pr[A wins] ≤ 1/2 + negl.
- **Single-message CCA security ≡ multi-message CCA security** (in PKE).
- **CCA Security of KEM** experiment:
  1. (pk, sk) ← KeyGen; (k, c) ← Encaps(pk); prepare k̂ (real k or random).
  2. A gets (pk, c, k̂); can query Decaps(sk, ·) for any c' ≠ c.
  3. A wins if it correctly identifies whether k̂ is real or random. Secure if Pr[A wins] ≤ 1/2 + negl.
- **Theorem**: CCA-secure KEM + CCA-secure symmetric cipher → CCA-secure hybrid PKE.
- **Why CPA-secure symmetric is insufficient for CCA-secure hybrid**: Counter mode is malleable (flip bits in plaintext by flipping bits in ciphertext). An adversary can submit a modified c'' and learn something from the decryption oracle.
- **Why CPA-secure KEM is insufficient**: The decryption oracle in the CCA game for hybrid PKE implicitly provides a decapsulation oracle for the KEM component.

### Q&A

**Q:** Describe the password oracle CCA attack in the context of a bank protocol.

**A:** A user encrypts their password using the bank's public key and sends c. The bank decrypts and replies "incorrect password" if the decryption doesn't match. An active adversary intercepts c, computes a modified c' (e.g., encryption of a known m'), forwards c' to the bank, and observes the response. If "incorrect password" is returned, the adversary learns that m' is not the correct password. By iterating this process with different modified ciphertexts, the adversary essentially obtains a decryption oracle service from the bank and can eventually recover the password.

---

**Q:** Define the CCA security experiment for public key encryption. What is the one restriction on the adversary's post-challenge decryption queries?

**A:** Experiment PubK^{cca}_{A,Π}(n): (1) Run KeyGen → (pk, sk); give pk to A. (2) A can query a decryption oracle Dec(sk, ·) polynomially many times (pre-challenge). (3) A submits (m₀, m₁); receive c* = Enc(pk, m_b). (4) A can query Dec(sk, ·) again (post-challenge) with the **restriction that A cannot query c* itself**. (5) A outputs b'; wins if b' = b. Security: Pr[A wins] ≤ 1/2 + negl. The restriction on c* is necessary — without it, the adversary trivially decrypts c* and wins with probability 1.

---

**Q:** Why is it insufficient to use only a CCA-secure symmetric cipher (without a CCA-secure KEM) in hybrid PKE to achieve CCA security?

**A:** In the hybrid scheme, the ciphertext is (c, c') where c = Encaps(pk) and c' = Enc_sym(k, m). During the CCA game, the adversary can submit modified ciphertexts (c̃, anything) as decryption queries. The hybrid decryption first runs Decaps(sk, c̃) to recover a key k̃, then decrypts the symmetric component. This gives the adversary implicit access to a **decapsulation oracle** for the KEM — decryption queries leak Decaps(sk, c̃). If the KEM is only CPA-secure (not CCA-secure), this decapsulation oracle access may break the KEM's security and hence the overall scheme.

---

**Q:** Demonstrate why using counter-mode encryption as the DEM in a hybrid PKE scheme fails to achieve CCA security.

**A:** In counter mode, ciphertext c' = (ctr, c'₁, c'₂, ...) where c'_i = F_k(ctr + i) ⊕ m_i. An adversary that intercepts (c, c') can produce c'' = (c, ctr, c'₁ ⊕ 0^ℓ ⊕ 1^ℓ, c'₂, ...). When submitted to the decryption oracle, the receiver decrypts c'' to yield (1^ℓ, 0^ℓ, ...) instead of the original (0^ℓ, 0^ℓ, ...). The adversary learns which block was modified and by how much — effectively getting information about the underlying plaintext, violating CCA security.

---

**Q:** State the theorem for building CCA-secure hybrid PKE from KEM and DEM. What security levels are required of each component?

**A:** **Theorem**: If the KEM is CCA-secure (as per the KEM CCA experiment with decapsulation oracle access) and the symmetric cipher (DEM) is CCA-secure, then the KEM/DEM hybrid encryption scheme is a CCA-secure public key encryption scheme. Both components must be CCA-secure — CPA or COA security is insufficient for either.

---

## Lecture 49: CCA Secure Public Key Ciphers Based on Diffie-Hellman Problems

### Summary
- El Gamal is CPA-secure (DDH assumption) but NOT CCA-secure due to multiplicative malleability.
- CCA attack on El Gamal: from c* = (c₁, c₂) = (g^β, m_b · g^{αβ}), adversary computes c̃ = (c₁, x · c₂) for known x; queries decryption; gets x · m_b; recovers m_b. Success probability = 1.
- DH-based CPA-secure KEM is also not CCA-secure: the decapsulation oracle implicitly gives DDH oracle access.
- Gap-CDH Assumption: CDH is hard even when the adversary has oracle access to a DDH solver.
- Gap-CDH based KEM: same construction as CDH-based KEM, but receiver checks that encapsulation c ∈ G before decapsulating; secure under gap-CDH in the random oracle model.
- DHIES (Diffie-Hellman Integrated Encryption Scheme) = gap-CDH KEM + authenticated encryption (symmetric).
- ECIES (Elliptic Curve Integrated Encryption Scheme) = DHIES instantiated with elliptic curve group.

### Key Definitions & Results

- **CCA Insecurity of El Gamal**: Adversary modifies c* = (c₁, c₂) to c̃ = (c₁, x · c₂) for known x ∈ G. Decryption oracle returns x · m_b. Since x is known, m_b = (x · m_b) · x^{−1}. Pr[A wins] = 1.
- **CPA-secure KEM is not CCA-secure**: Via decapsulation oracle, adversary picks random c' = g^{β'} ∈ G and random z' ∈ G; computes k' = H(z'); asks for Decaps(c'). If Decaps returns k' = H(g^{αβ'}), by comparing k' with H(z'), adversary determines if (u, c', z') is a DDH triplet. This gives the adversary a DDH oracle.
- **Gap-CDH Problem**: Given g^α, g^β (random), compute g^{αβ}, even with oracle access to a DDH solver (which answers "is (g^α, v, w) a DH-triplet?" for any (v, w)).
- **Gap-CDH Assumption**: For all PPT A with DDH oracle: Pr[A wins gap-CDH experiment] ≤ negl.
- **Candidate groups for gap-CDH**: Elliptic curve groups mod prime; prime-order multiplicative subgroups of Z*_p.
- **CCA-Secure KEM (gap-CDH)**: Same as CPA KEM but Decaps checks c ∈ G before decapsulating. Security: if gap-CDH holds, then under RO model, decapsulation oracle queries give the adversary only DDH oracle access — which by gap-CDH doesn't help solve CDH. So CCA ≡ CPA for this KEM.
- **Security argument**: Decapsulation queries provide DDH oracle. By gap-CDH, CDH is still hard. With CDH hard and RO model, CPA security holds. Hence CCA ≡ CPA here.
- **DHIES**: CCA-secure KEM (gap-CDH, RO) + authenticated encryption (encrypt-then-MAC or AEAD). CCA-secure hybrid PKE.
- **ECIES**: DHIES with underlying group being an elliptic curve group over prime field. Practical standard.

### Q&A

**Q:** Demonstrate that El Gamal is not CCA-secure using its multiplicative malleability.

**A:** In the CCA game, adversary receives c* = (c₁, c₂) = (g^β, m_b · g^{αβ}) encrypting m_b ∈ {m₀, m₁}. Adversary picks x ← G and computes c̃ = (c₁, x · c₂) = (g^β, x · m_b · g^{αβ}). Since c̃ ≠ c*, adversary queries the decryption oracle, which returns x · m_b. Adversary computes m_b = (x · m_b) · x^{−1}. This identifies b with probability 1, breaking CCA security.

---

**Q:** Explain why the CDH-based CPA-secure KEM is not CCA-secure. What assumption does this motivate?

**A:** In the CCA game, adversary picks random c' = g^{β'} and z' ∈ G, computes k' = H(z'). Queries Decaps(c') → k = H(g^{αβ'}). If k = k', then (u = g^α, c' = g^{β'}, z') is likely a DDH triplet (by RO uniqueness). If k ≠ k', it's not. So decapsulation queries function as a DDH oracle. Since the CDH-based KEM was only proven CPA-secure under CDH (not gap-CDH), this DDH oracle access is not accounted for. This motivates the **gap-CDH assumption**: CDH remains hard even with DDH oracle access.

---

**Q:** State the gap-CDH assumption formally.

**A:** **Gap-CDH Experiment**: Challenger picks α, β ← Z_q; gives (g^α, g^β) to A. A may query a DDH oracle: on input (v, w), oracle outputs 1 iff (g^α, v, w) is a valid DH-triplet (i.e., w = v^α). After polynomially many queries, A outputs w*. A wins if w* = g^{αβ}. **Gap-CDH Assumption**: Pr[A wins] ≤ negl for all PPT A.

---

**Q:** Describe DHIES and ECIES, and state the security guarantee.

**A:** **DHIES** (Diffie-Hellman Integrated Encryption Scheme): Key generation uses DH (sk = α, pk = g^α). Encapsulation: pick random β; c = g^β; k = H(g^{αβ}). DEM: any authenticated encryption scheme (e.g., CBC-Enc + HMAC via encrypt-then-MAC). Overall ciphertext: (c, c') = (g^β, AE_k(m)). **ECIES** instantiates this with an elliptic curve group. **Security**: CCA-secure under the gap-CDH assumption in the random oracle model (KEM) combined with CCA-security of the authenticated encryption (DEM), giving CCA-secure hybrid PKE.

---

**Q:** Why does adding a group membership check (c ∈ G) to the decapsulation algorithm make the KEM CCA-secure?

**A:** In the CCA attack, adversary tries to query decapsulation on c' ∉ G to potentially extract useful information. By checking c ∈ G before decapsulating, invalid queries are immediately rejected with an error, giving the adversary no information. For valid queries c' ∈ G, c' ≠ c, the decapsulation oracle acts as a DDH oracle. Under the gap-CDH assumption, having a DDH oracle doesn't help solve CDH, so the CCA adversary gains no advantage over a CPA adversary. Since the KEM is already CPA-secure under CDH (in the RO model), it is also CCA-secure under gap-CDH.

---

## Lecture 50: CCA Secure Public Key Ciphers Based on RSA Assumption

### Summary
- Plain RSA is malleable: from Enc(m) = m^e mod N, compute c' = α^e · c mod N = Enc(α · m). Not CCA-secure.
- RSA PKCS#1 v1.5 (padded RSA) is CCA-insecure via Bleichenbacher's attack: adversary submits modified ciphertexts, receiver's error/success response leaks information about the unknown plaintext.
- RSA OAEP (Optimal Asymmetric Encryption Padding): padding based on a 2-round Feistel network with hash functions G and H; then apply RSA. Proven CCA-secure in the random oracle model under RSA assumption.
- RSA OAEP encryption: c = f_e(s || t) where s = (m || 0^{k₁}) ⊕ G(r) and t = H(s) ⊕ r; the hash functions are modeled as ROs.
- OAEP CPA security idea: adversary cannot recover s from c without solving RSA; hence cannot query H(s) to find r; hence cannot compute G(r) to recover m.
- OAEP CCA security idea: Class 1 DO queries (self-generated ciphertexts) give no new info; Class 2 DO queries (random) are almost always rejected as malformed.
- RSA-based CCA-secure KEM: pick x ← Z*_N, c = x^e mod N, k = H(x). Secure under RSA assumption in random oracle model.
- Hybrid RSA: combine RSA KEM + authenticated encryption for CCA-secure PKE with arbitrary message lengths.

### Key Definitions & Results

- **Malleability of Plain RSA**: Given c = m^e mod N and α ∈ Z*_N, compute c' = α^e · c mod N = (α · m)^e mod N = Enc(α · m). Adversary does not know m but can produce encryption of α · m.
- **CCA Break of Plain RSA**: Adversary receives challenge c* = m_b^e. Computes c̃ = α^e · c*. Queries decryption: gets α · m_b. Recovers m_b = (α · m_b) · α^{−1}.
- **RSA PKCS#1 v1.5**: Format: [0x00 | 0x02 | r (no 0-bytes) | 0x00 | m]. Encrypt padded message as RSA. Receiver decrypts, checks format.
- **Bleichenbacher's Attack**: Active adversary picks s ← Z*_N, sends c' = s^e · c mod N to receiver. Receiver decrypts to s · m̂, checks padding format. "Error: incorrect format" reveals that the first two bytes of s · m̂ are not 0x00 0x02, giving information about m̂ (and hence m). Sending many such modified ciphertexts with different s allows adversary to learn the full plaintext via a "padding oracle."
- **RSA OAEP Encryption**: Given message m ∈ {0,1}^ℓ and hash functions G: {0,1}^{k₀} → {0,1}^{ℓ+k₁} and H: {0,1}^{ℓ+k₁} → {0,1}^{k₀}, with ℓ + k₀ + k₁ < ||N||:
  - Pick r ← {0,1}^{k₀}.
  - s = (m || 0^{k₁}) ⊕ G(r); t = H(s) ⊕ r.
  - m̂ = s || t (interpreted as element of Z_N); c = m̂^e mod N.
- **RSA OAEP Decryption**: c^d mod N = m̂; parse as (s, t); r = t ⊕ H(s); m' || z = s ⊕ G(r); check z = 0^{k₁}, output m' or reject.
- **CPA Security of OAEP** (high level): To learn m, adversary must query G(r). To do so, it must recover r from c. r can be recovered from s via s = t ⊕ H(s) ⊕ r, but only if s is known. Recovering s from c = (s || t)^e mod N is equivalent to solving RSA. Under RSA assumption, this is infeasible, so adversary doesn't query G(r), so m ⊕ G(r) is random. CPA-secure in ROM.
- **CCA Security of OAEP** (high level): Decryption oracle queries fall into two classes: (1) Adversary-generated from known m — no new info. (2) Random queries — almost certainly rejected by the format check (k₁ zeros absent). Hence, DO is useless; reduce to CPA case.
- **RSA-based CCA-Secure KEM**:
  - KeyGen: run GenRSA → (N, e, d); set pk = (N, e, H), sk = (N, d, H).
  - Encaps(pk): x ← Z*_N; c = x^e mod N; k = H(x); output (k, c).
  - Decaps(sk, c): x = c^d mod N; k = H(x); output k.
  - Security: CCA-secure under RSA assumption in ROM.
- **Security intuition for RSA KEM**: Computing x from c is RSA-hard. Decapsulation queries for c_i ≠ c reveal H(x̃_i) where x̃_i ≠ x; reveals nothing about H(x) in ROM.

### Q&A

**Q:** Prove the malleability of plain RSA and use it to show it is not CCA-secure.

**A:** **Malleability**: Given c = m^e mod N, pick any α ∈ Z*_N. Compute c' = α^e · c mod N = α^e · m^e mod N = (α · m)^e mod N. So c' is a valid RSA encryption of α · m, even though the adversary doesn't know m. **CCA Break**: In the CCA game, adversary receives c* = m_b^e for unknown b. Pick any α ≠ 1. Compute c̃ = α^e · c* mod N = Enc(α · m_b). Since c̃ ≠ c*, query Dec(c̃) to get α · m_b. Compute m_b = (α · m_b) · α^{−1} mod N. Correctly identify b, winning with probability 1.

---

**Q:** Explain Bleichenbacher's attack on RSA PKCS#1 v1.5.

**A:** The receiver's error behavior is: if the decrypted padded message does not have the format 0x00 0x02 ... 0x00 ..., output "format error." An adversary with eavesdropped ciphertext c = RSA(m̂): picks random s ∈ Z*_N; computes c' = s^e · c mod N = RSA(s · m̂); sends c' to receiver. If "format error" is returned, adversary learns that s · m̂ does NOT start with 0x00 0x02. If no error, s · m̂ starts with 0x00 0x02. Each response yields information about m̂ and hence m. By choosing s carefully and iterating, adversary narrows down m̂ (and m) to a small interval. With polynomially many queries, the full plaintext m is recovered. This is a **padding oracle attack** analogous to CBC padding oracle attacks.

---

**Q:** Describe the OAEP padding scheme and explain at a high level why it achieves CCA security.

**A:** **OAEP Padding** (2-round Feistel with ROs G and H): Input m ∈ {0,1}^ℓ; random r ∈ {0,1}^{k₀}. Round 1: s = (m || 0^{k₁}) ⊕ G(r). Round 2: t = H(s) ⊕ r. Padded message m̂ = s || t; ciphertext c = m̂^e mod N. **CCA security** (high level): Adversary's DO queries divide into: (1) Self-generated ciphertexts from known m — reveal nothing new. (2) Random bit strings as ciphertexts — almost certainly fail the k₁-zero format check (since a random m̂ almost never has k₁ trailing zeros in the m-part after decoding), so they are rejected. In both cases, the DO is useless, reducing CCA to CPA. CPA security follows because recovering m requires knowing G(r), which requires knowing r or s, and recovering s from c is as hard as inverting RSA.

---

**Q:** Describe the RSA-based CCA-secure KEM and explain why the random oracle model is essential.

**A:** **KEM**: Encaps picks x ← Z*_N at random, computes c = x^e mod N (encapsulation), k = H(x) (key). Decaps(c) = H(c^d mod N) = H(x). **Why ROM is essential**: The key k = H(x) must be indistinguishable from a random key to the adversary. If H were not a RO, the adversary could potentially evaluate H at a "nearby" point or exploit its structure. In the ROM, H is a truly random function; the adversary has no information about H(x) unless it explicitly queries H at x. But to query H(x), it needs to recover x from c, which is the RSA problem. Since RSA is hard, the adversary cannot obtain H(x), and k is information-theoretically hidden from it.

---

**Q:** Compare the security of RSA OAEP vs. RSA PKCS#1 v1.5 and state when each is appropriate.

**A:** **RSA PKCS#1 v1.5**: Historically used; format-based padding provides randomness. However, Bleichenbacher's 1998 attack shows it is NOT CCA-secure — the receiver's format-checking behavior acts as a padding oracle. **RSA OAEP**: Provably CCA-secure in the random oracle model under the RSA assumption (Fujisaki-Okamoto; Bellare-Rogaway). The 2-round Feistel structure ensures that any tampering with the ciphertext is detected with overwhelming probability (the k₁-zero check). **Appropriateness**: RSA OAEP should always be preferred for any application requiring CCA security (which includes most real-world settings). PKCS#1 v1.5 is legacy and should not be used in new systems; its use has led to real-world attacks (e.g., on TLS).

---

*This study material covers all key technical content from Lectures 41–50, including formal definitions, reduction-based security proofs, construction details, and exam-style questions with complete answers. Good luck on your exam.*

Here is a brief report of what was produced:

**Coverage**: All 10 lectures (41–50) were read and processed in full. Lecture 46 required two partial reads due to file size.

**Content produced for each lecture**:
- A concise bullet-point summary (7–10 points)
- All named definitions, theorems, and security notions with formal detail (e.g., experiment descriptions, reduction steps, complexity bounds)
- 5 Q&A pairs per lecture, mixing conceptual and applied questions with complete, technically precise answers

**Topics covered across the 10 lectures**:
- Lec 41: Elliptic curve groups, point addition, Hasse bound, weak curves
- Lec 42: H_DL compression function, Pedersen commitment (binding, hiding, homomorphism)
- Lec 43: PKE syntax, COA/CPA/multi-message equivalence in PKE, impossibility of perfect PKE
- Lec 44: El Gamal PKE, DDH-based CPA security proof, multiplicative homomorphism
- Lec 45: Z*_N, Euler's totient, RSA permutation, Factoring vs. RSA assumptions, trapdoor permutations
- Lec 46: Plain RSA attacks (small exponent, broadcast/CRT), padded RSA, RSA over Z_N, CRT speedup
- Lec 47: KEM/DEM paradigm, hybrid encryption, CPA security of KEM+DEM, CDH/DDH-based KEM
- Lec 48: CCA motivation (3 real-world scenarios), CCA experiment for PKE and KEM, CCA-secure hybrid
- Lec 49: El Gamal CCA break, gap-CDH assumption, CCA-secure DH KEM, DHIES and ECIES
- Lec 50: Plain RSA malleability, Bleichenbacher's attack (PKCS#1 v1.5), RSA OAEP, RSA CCA KEM