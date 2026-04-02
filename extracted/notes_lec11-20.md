All 10 lectures have been read. Now I'll produce the comprehensive study material.

---

# Foundations of Cryptography — Lectures 11–20: Complete Study Notes

---

## Lecture 11: Provably Secure Instantiation of PRG

### Summary
- The central question: do PRGs actually exist? Answer: yes, provably, if one-way functions (OWFs) exist.
- Two paradigms: **provably secure** constructions (from OWFs) vs. **practical/heuristic** constructions (fast but unproven).
- **One-Way Function (OWF)**: easy to compute, hard to invert — formalized by the Invert experiment.
- **One-Way Permutation (OWP)**: an OWF that is also a bijection; each output has a *unique* preimage.
- **Hard-Core Predicate (HCP)**: a Boolean function hc(x) that is poly-time computable from x, but computationally indistinguishable from a random bit given only f(x). Modeled by the Hard-Core Experiment.
- **Goldreich-Levin (GL) Theorem**: given any OWF/OWP f, construct g(x,r) = (f(x), r). Then gl(x,r) = ⊕(x_i · r_i) (inner product mod 2) is a hard-core predicate for g.
- **PRG with 1-bit expansion**: G(s) = (f(s), hc(s)) where f is an OWP and hc is its HCP. Output is n+1 bits from an n-bit seed. Provably a PRG.
- **PRG with arbitrary expansion**: sequentially compose the 1-bit PRG L times; output is r₁, r₂, …, r_L, s_L. Security proved via hybrid argument with L intermediate hybrids.
- Each hybrid differs from the next by one invocation of G; indistinguishability between consecutive hybrids reduces to PRG security; polynomial hybrids give negligible total advantage.

### Key Definitions & Results
- **One-Way Function**: f:{0,1}* → {0,1}* s.t. (1) poly-time computable; (2) for all PPT A, Pr[A(f(x)) ∈ f⁻¹(f(x))] ≤ negl(n), where x is chosen uniformly.
- **Invert Experiment** (Invert_{A,f}(n)): verifier picks random x, gives f(x) to A; A wins if it outputs any x' with f(x') = f(x). f is a OWF iff all PPT A win with probability ≤ negl(n).
- **One-Way Permutation (OWP)**: OWF that is a bijection; unique preimage for every y.
- **Hard-Core Predicate**: hc:{0,1}* → {0,1} is a HCP for f if (1) hc(x) is poly-time computable; (2) for all PPT A, Pr[A(f(x)) = hc(x)] ≤ 1/2 + negl(n).
- **Hard-Core Experiment**: verifier picks random x, gives f(x) to A; A outputs a bit b; wins if b = hc(x).
- **Goldreich-Levin Theorem**: For any OWF/OWP f, define g(x,r) = (f(x), r). Then gl(x,r) = ⊕ᵢ xᵢrᵢ (mod 2) is a hard-core predicate for g.
- **PRG with 1-bit expansion**: G(s) = (f(s) ∥ hc(s)). If f is OWP and hc is its HCP, then G is a PRG expanding n bits to n+1 bits.
- **Sequential Composition Theorem**: If G is a PRG with 1-bit expansion, then G_new (L sequential compositions) is a PRG expanding n bits to n+L bits. Proved by hybrid argument over L hybrids.
- **Hybrid Argument**: Security proof technique introducing L intermediate constructions (hybrids) between a "true random" distribution and the PRG output; each adjacent pair is indistinguishable by reduction to underlying primitive.

### Q&A

**Q:** What are the two requirements of a one-way function, and why is the inversion success probability bounded by negl(n) rather than 0?
**A:** (1) Easy to compute: f(x) computable in poly-time in |x|. (2) Hard to invert: no PPT algorithm can find a preimage of a random y except with negligible probability. It is not 0 because a guessing adversary always has a nonzero (though negligible) chance of guessing correctly; bounding by negl(n) is the standard in computational security.

**Q:** State the Goldreich-Levin theorem precisely and explain the intuition.
**A:** Given OWF/OWP f, define g(x,r) = (f(x), r). Then gl(x,r) = ⊕ᵢ (xᵢ · rᵢ) mod 2 is a hard-core predicate for g. Intuition: Since x is unknown to anyone seeing only f(x), the inner product of x with a random r is essentially a random bit; guessing it requires knowing the individual bits of x, which is as hard as inverting f.

**Q:** Explain the hybrid argument for proving the sequential composition of PRGs is secure.
**A:** Introduce L+1 hybrids H₀ (all truly random) through H_L (all pseudorandom). Each adjacent pair H_i, H_{i+1} differs in exactly one invocation of G. If any PPT D distinguishes H_i from H_{i+1}, we reduce D to a distinguisher for G, contradicting PRG security. By triangle inequality over L negligible gaps, H₀ and H_L are computationally indistinguishable.

**Q:** Why is the function f(x,y) = x·y (product of two random natural numbers) NOT a one-way function, but f(p,q) = p·q for large random primes IS conjectured to be one?
**A:** For general naturals: if z is even (probability 3/4 over odd/odd, odd/even, even/odd, even/even pairs), output (2, z/2) as a preimage — succeeds with probability ≥ 3/4, which is non-negligible. For large primes: factoring a product of two large (~1024-bit) primes has no known polynomial-time algorithm; inversion probability is believed to be negligible. This is the integer factoring assumption.

**Q:** What is the difference between an OWF and an OWP, and why does it matter for PRG construction?
**A:** An OWP is additionally a bijection (one-to-one and onto). For a PRG with 1-bit expansion G(s) = (f(s) ∥ hc(s)), f must be a permutation: if f is not a bijection, f(s) for a uniformly random s is not uniformly distributed over {0,1}ⁿ, so the first n output bits of G would not match the distribution of a true RNG. The OWP property guarantees f(s) is uniform when s is uniform.

---

## Lecture 12: Practical Instantiations of PRG

### Summary
- Practical PRGs are **not provably secure** — security is heuristic (no reported attacks since construction).
- All practical PRGs follow the **Init / GetNextBit abstraction**: Init sets initial state from seed (and optional IV); GetNextBit updates state and outputs one bit.
- **LFSR (Linear Feedback Shift Register)**: n registers, linear feedback; generates output by right-shifting and XOR-ing a linear combination of registers. A maximum-length LFSR cycles through all 2ⁿ−1 non-zero states.
- **LFSR attack**: by observing 2n output bits, an adversary recovers the initial state (first n bits = initial state) and solves a system of n linear equations in n unknowns (the feedback coefficients) → completely breaks LFSR in polynomial time.
- **Non-linearity** is required: (a) non-linear feedback function; (b) non-linear output function using 1 LFSR or combining multiple LFSRs.
- **Trivium**: 3 combined FSRs of sizes 93, 84, 111. Non-linear output (XOR of two registers per FSR); non-linear feedback (cross-FSR XOR). Considered practically secure.
- **RC4**: software-based PRG; state = a 256-byte array (permutation of 0–255); 16-byte key. Initialization creates key-dependent permutation; state update shuffles bytes and outputs one byte per iteration.
- **RC4 vulnerability**: Mantin-Shamir showed the 2nd output byte is 0 with probability 2/256 (not 1/256). A simple distinguisher exploiting this has advantage 1/256, which is non-negligible. RC4 is no longer recommended.

### Key Definitions & Results
- **LFSR of degree n**: n registers S₀…S_{n-1}, feedback coefficients c₀…c_{n-1} ∈ {0,1}. Each clock: S₀ is output, all registers right-shift, new S_{n-1} = XOR of cᵢ·Sᵢ.
- **Maximum-length LFSR**: cycles through all 2ⁿ−1 non-zero states before repeating.
- **LFSR insecurity**: First n output bits reveal initial state; output bits y_{n+1}…y_{2n} give n linear equations in feedback coefficients → system solvable in poly time. Attack complexity: O(n²) (Gaussian elimination).
- **Trivium**: 3 FSRs (sizes 93, 84, 111) in a circular arrangement; cross-FSR XOR feedbacks; output = XOR of outputs of each FSR (each = XOR of rightmost register and one other). No practical attack reported.
- **RC4 Init**: Key K (16 bytes) expanded to 256 bytes (cyclic repetition); S initialized as identity permutation; 256 iterations of j = (j + S[i] + K[i]) mod 256, swap S[i] and S[j].
- **RC4 GetNextBit**: i++; j = (j + S[i]) mod 256; swap S[i], S[j]; t = (S[i]+S[j]) mod 256; output S[t].
- **RC4 Vulnerability (Mantin-Shamir)**: Pr[2nd output byte = 0] = 2/256 instead of 1/256; distinguishing advantage = 1/256.

### Q&A

**Q:** Why is a maximum-length LFSR of degree n not a secure PRG despite cycling through 2ⁿ−1 states?
**A:** The adversary can recover both the initial state and feedback coefficients by observing only 2n output bits. The first n bits directly give the initial state (since each clock outputs S₀, which cycles through the initial register contents). The next n bits yield n linear equations in the n feedback coefficients, solvable in poly-time by Gaussian elimination. Once key and coefficients are known, all future output is predictable.

**Q:** What are the two approaches to adding non-linearity to a feedback shift register?
**A:** (1) Non-linear feedback: the new value of the last register is a non-linear function of the current registers (instead of a linear XOR). (2) Non-linear output: (a) one LFSR with a non-linear output function applied to the register contents; (b) multiple LFSRs combined with a non-linear combiner function. Trivium uses both: cross-FSR XOR feedbacks and XOR-based non-linear per-FSR outputs.

**Q:** Describe the RC4 initialization algorithm and explain why the result is a "key-dependent permutation."
**A:** The 256-byte array S is initialized as identity (S[i]=i). The 16-byte key K is repeated to fill 256 bytes. For i = 0…255: j = (j + S[i] + K[i]) mod 256; swap S[i] and S[j]. At each step, j's update depends on the key byte K[i], so different keys produce different final permutations of {0,…,255}. The swap operation preserves the permutation property throughout.

**Q:** What exactly is the Mantin-Shamir attack on RC4, and what does it show?
**A:** They proved that even with a uniform initialization, the 2nd output byte of RC4 is 0 with probability 2/256, not the expected 1/256. A distinguisher checks the 2nd output byte: if it is 0, output "RC4"; otherwise output "random." When given RC4 output, the distinguisher is correct with prob 2/256; when given truly random, correct with prob 1/256. Distinguishing advantage = |2/256 − 1/256| = 1/256, which is non-negligible → RC4 fails the PRG definition.

**Q:** Compare the provably secure PRG (from OWF) with practical PRGs (LFSR/RC4) on security and efficiency.
**A:** Provably secure: mathematical proof that no PPT distinguisher exists; security reduces to OWF hardness. But computationally expensive — impractical. Practical (LFSR, RC4, Trivium): extremely fast in hardware/software; no provable security guarantee — only heuristic security (no known attacks). LFSR alone is broken; Trivium and (formerly) RC4 were used in practice, but RC4 now deprecated due to reported biases.

---

## Lecture 13: CPA Security

### Summary
- **Stream cipher limitation 1**: Deterministic encryption ⟹ not multi-message secure; encrypting the same message twice with the same key produces identical ciphertexts. Adversary exploits: if both ciphertexts in a pair are equal ⟹ same message was encrypted.
- **Stream cipher limitation 2**: Encrypting a long message by splitting into blocks and encrypting each with the same key is not COA-secure; repeated blocks produce repeated ciphertext blocks.
- Both limitations stem from the **deterministic nature** of stream cipher encryption; fix: randomized encryption.
- **Real-world CPA motivation**: British breaking German codes by planting sea mines (Germans encrypted known locations → British obtained (message, ciphertext) pairs). Battle of Midway: US Navy forced Japanese to encrypt a known message ("low water at AF") to confirm AF = Midway Island.
- **CPA (Chosen-Plaintext Attack) model**: adversary gets an **encryption oracle** — it can adaptively query encryptions of messages of its choice; models scenarios where adversary influences sender to encrypt arbitrary messages.
- **Single-message CPA experiment** (PrivK^{cpa}_{A,Π}(n)): pre-challenge training → challenge (adversary submits m₀, m₁ of equal length) → post-challenge training → output. Adversary wins if it identifies which message was encrypted. Scheme is secure if Pr[A wins] ≤ 1/2 + negl(n).
- **Multi-message CPA security**: adversary submits vectors of messages. Key result: **single-message CPA security ⟺ multi-message CPA security** (unlike the COA world). Proof: since encryption must be randomized, encrypting each block independently still hides information.
- Practical consequence: we only need to design CPA-secure schemes for fixed-length messages, then block-encrypt larger messages.

### Key Definitions & Results
- **CPA (Chosen-Plaintext Attack)**: adversary gets adaptive encryption oracle access before and after the challenge phase.
- **Single-message CPA Security**: Pr[PrivK^{cpa}_{A,Π}(n) = 1] ≤ 1/2 + negl(n) for all PPT A.
- **Multi-message CPA Security** (PrivK^{cpa-mult}_{A,Π}(n)): same experiment but challenge is a pair of equal-length message *vectors*; Pr[A wins] ≤ 1/2 + negl(n).
- **Equivalence Theorem**: Single-msg CPA security ⟺ multi-msg CPA security. (This does NOT hold for COA.)
- **Key insight for CPA security**: encryption must be **randomized** (fresh randomness per encryption), otherwise the same (key, message) pair always yields the same ciphertext and the adversary can detect repetitions.

### Q&A

**Q:** Give a concrete adversary that breaks multi-message COA security of a stream cipher.
**A:** Adversary submits m⃗₀ = (0…0, 0…0) and m⃗₁ = (0…0, 1…1). Challenger encrypts one vector; adversary sees (c₁, c₂). Since stream cipher is deterministic: if c₁ = c₂, the encrypted vector must be m⃗₀ (both blocks identical); if c₁ ≠ c₂, it's m⃗₁. Adversary wins with probability 1.

**Q:** What are the four phases of the single-message CPA experiment?
**A:** (1) Pre-challenge training phase: adversary queries encryption oracle adaptively on chosen messages. (2) Challenge phase: adversary submits (m₀, m₁) of equal length; challenger encrypts m_b for random b and returns c*. (3) Post-challenge training phase: adversary continues querying encryption oracle. (4) Output phase: adversary outputs b'. Win condition: b' = b.

**Q:** Why does the CPA model allow the adversary to query the encryption oracle on the challenge messages m₀ and m₁ themselves during the training phases?
**A:** In real-world scenarios, the adversary might already possess encryptions of the very messages it is targeting (e.g., the Japanese encoding AF was already in use). A truly secure scheme must remain secure even then — i.e., even if the adversary has seen encryptions of both challenge messages, the fresh encryption c* must not reveal which was chosen. This requirement forces the scheme to use fresh randomness each time.

**Q:** Prove that single-message CPA security implies multi-message CPA security (sketch).
**A:** Suppose scheme Π is single-msg CPA-secure but there exists PPT adversary A breaking multi-msg CPA. We construct A' attacking single-msg CPA: A' runs A in simulation, randomly picking one index i and forwarding the i-th pair (m₀ᵢ, m₁ᵢ) as the single-msg challenge, forwarding the challenge ciphertext as position i in the vector, and answering remaining positions using its encryption oracle. Since Π is randomized, each encryption uses fresh randomness, so A's view is identically distributed. A's non-negligible advantage translates to A's advantage, contradiction.

**Q:** Why must a CPA-secure scheme necessarily be randomized?
**A:** If encryption is deterministic, Enc(k, m) always yields the same ciphertext. An adversary queries Enc(k, m₀) in the pre-challenge phase. Then if c* = Enc(k, m₀), c* matches its stored value → adversary identifies the encrypted message with probability 1. Thus a deterministic scheme cannot be CPA-secure; fresh per-encryption randomness is necessary.

---

## Lecture 14: Pseudo Random Functions (PRFs)

### Summary
- A **Pseudo-Random Function (PRF)** is a keyed deterministic function F:{0,1}ⁿ × {0,1}ˡ → {0,1}^L. Key is chosen once uniformly at random and kept secret.
- Security: F_k (with random k) is computationally indistinguishable from a **Truly Random Function (TRF)** — an unkeyed function whose output is an independent, uniformly random L-bit string for each new input.
- The **PRF indistinguishability experiment**: distinguisher D queries a challenger adaptively on x inputs; challenger responds using either TRF (b=0) or PRF with random key (b=1); D must identify b. Secure if Pr[D wins] ≤ 1/2 + negl(n).
- Shown that the function F_k(x) = x ⊕ k is NOT a PRF (XOR-linearity is detectable).
- **Pseudo-Random Permutation (PRP)** / **Block Cipher**: PRF where F_k is a bijection (same block and output length L). Security: indistinguishable from a Truly Random Permutation (TRP).
- **Strong PRP (SPRP)**: PRP secure even if distinguisher also has oracle access to F_k⁻¹.
- Relationship: every SPRP is a PRP; every PRP (with L ≥ l and L poly in n) is also a PRF (by birthday paradox: collision probability is q²/2^L which is negligible for poly q and poly L).
- **PRG from PRF**: G(k) = F_k(1) ∥ F_k(2) ∥ … ∥ F_k(t). Provably a PRG if F is a PRF. Reduction: PRF-distinguisher simulates PRG-distinguisher.

### Key Definitions & Results
- **Truly Random Function (TRF)**: conceptually a table with 2ˡ rows; each row is an independent uniform L-bit string. Querying TRF on any unseen x gives a fresh uniform string independent of all previous outputs.
- **PRF**: F:{0,1}ⁿ × {0,1}ˡ → {0,1}^L. Secure if for all PPT D: |Pr[D^{F_k(·)}(1ⁿ)=1] − Pr[D^{f(·)}(1ⁿ)=1]| ≤ negl(n), where f is TRF.
- **PRF Indistinguishability Experiment**: challenger tosses coin b; if b=0 responds with TRF outputs; if b=1 responds with F_k(·) for random k. D outputs b'; secure if Pr[D outputs correct b] ≤ 1/2 + negl(n).
- **PRP (Block Cipher)**: PRF where F_k is a bijection ({0,1}^L → {0,1}^L) indistinguishable from a TRP.
- **Strong PRP (SPRP)**: PRP secure against D with forward and inverse oracle access.
- **PRP ⊇ SPRP**: SPRP implies PRP. The converse may not hold.
- **PRP ≈ PRF for large L**: A secure PRP is also a PRF if L is polynomial in n; proof uses the fact that a TRP and TRF are indistinguishable with probability ≥ 1 − q²/2^L (birthday bound).
- **PRG from PRF Construction**: G_k = F_k(1) ∥ F_k(2) ∥ … ∥ F_k(t). Security proof: PRF-D queries challenger for y₁=F(1),…,y_t=F(t), concatenates, runs PRG-D as subroutine. Distinguishing advantage of PRF-D equals that of PRG-D; by PRF security, both are negligible.
- **Non-PRF example**: F_k(x) = k ⊕ x. Distinguisher queries F_k(x₁), F_k(x₂); checks if y₁ ⊕ y₂ = x₁ ⊕ x₂. Always true for PRF, true with prob 1/2ⁿ for TRF. Advantage ≈ 1 → not a PRF.

### Q&A

**Q:** What is the conceptual difference between a TRF and a PRF, and why does the PRF indistinguishability experiment use adaptive queries?
**A:** A TRF is truly random: each unseen query gives an independent uniform output, impossible to predict from previous outputs. A PRF has a fixed (secret) key; its outputs are deterministic but computationally look random. Adaptive queries model real-world use where the key is fixed and the adversary can choose inputs based on previous responses — exactly how, e.g., an encryption oracle is used in CPA scenarios.

**Q:** Prove that F_k(x) = x ⊕ k is not a PRF.
**A:** Distinguisher D queries on x₁ ≠ x₂, gets y₁, y₂. D checks if y₁ ⊕ y₂ = x₁ ⊕ x₂. If b=1 (PRF), then yᵢ = xᵢ ⊕ k, so y₁ ⊕ y₂ = x₁ ⊕ x₂ — check always passes (probability 1). If b=0 (TRF), y₁ and y₂ are independent uniforms; Pr[y₁ ⊕ y₂ = x₁ ⊕ x₂] = 1/2ⁿ. Distinguishing advantage = 1 − 1/2ⁿ ≈ 1 → not a PRF.

**Q:** State the relationship between PRP and PRF. Under what condition is a PRP also a PRF?
**A:** A PRP is a PRF where F_k is a bijection. A PRP is also a PRF when the output length L is at least polynomial in the security parameter n. Proof sketch: TRF and TRP are distinguishable only when a collision occurs among queries; by birthday paradox, the collision probability for q queries is q²/2^L, which is negligible for poly q and poly L. Conditioned on no collision, TRP and TRF are identically distributed. Since PRP is indistinguishable from TRP, it is also indistinguishable from TRF.

**Q:** Describe the construction of a PRG from a PRF and its security proof strategy.
**A:** Construction: G(k) = F_k(1) ∥ F_k(2) ∥ … ∥ F_k(t) for t polynomial in n. Security: Suppose PRG-distinguisher D_G exists. Build PRF-distinguisher D_F: query challenger for values at inputs 1…t, concatenate to get Y, run D_G on Y, output D_G's answer. If challenger used PRF (b=1), Y is exactly G(k) — a PRG output. If challenger used TRF (b=0), Y is t independent uniform L-bit strings — a truly random generator output. So D_F's advantage equals D_G's advantage; PRF security forces both to be negligible.

**Q:** How does a Strong PRP (SPRP) differ from a PRP, and why is the distinction important?
**A:** A PRP is indistinguishable from a TRP even when the distinguisher queries the forward function. An SPRP is additionally secure when the distinguisher also queries the inverse F_k⁻¹. This matters for modes of operation: CBC decryption uses F_k⁻¹, so if the block cipher is only a PRP (not SPRP), an adversary with decryption oracle access might distinguish it from a random permutation. SPRP provides the strongest block cipher security guarantee.

---

## Lecture 15: CPA-Secure Encryption from PRF

### Summary
- Goal: construct a concrete CPA-secure encryption scheme using a PRF.
- **Step 1**: Design an idealized scheme Π' using a TRF: Enc(f, m) = (x, f(x) ⊕ m) where x ←\$ {0,1}ˡ. Key is a TRF f (exponentially large, impractical). Proved CPA-secure.
- **CPA security proof for TRF-based scheme**: Let Repeat = event that the x* used in challenge ciphertext coincides with some x used in an oracle query. Pr[A wins] ≤ Pr[Repeat] + Pr[A wins | ¬Repeat] ≤ Q(n)/2ˡ + 1/2. Since Q(n)/2ˡ is negligible, the scheme is CPA-secure.
- **Step 2**: Replace TRF with PRF F_k. New scheme Π: Enc(k, m) = (x, F_k(x) ⊕ m); Dec(k, (x,c)) = F_k(x) ⊕ c. Key is a random n-bit string k (efficient!).
- **Security of Π**: If Π is not CPA-secure, then there is a CPA adversary A with non-negligible advantage. We build a PRF-distinguisher D that simulates the CPA game using its oracle. If oracle is TRF → ciphertexts look like Π' → A's advantage is ≤ 1/2 + negl; if oracle is PRF → ciphertexts look like Π → A's advantage is the claimed non-negligible amount. Distinguishing advantage of D equals the gap → contradicts PRF security.
- **Drawbacks of the constructed scheme**: (1) Ciphertext expansion: |c| = l + L bits vs. |m| = L bits. If l = L, ciphertext is twice as large as plaintext. (2) Fresh randomness x needed for every encryption (computationally expensive).

### Key Definitions & Results
- **TRF-based CPA scheme Π'**: KeyGen outputs a random function f:{0,1}ˡ → {0,1}^L. Enc(f,m): x ←\$ {0,1}ˡ; output (x, f(x) ⊕ m). Dec(f,(x,c)): output f(x) ⊕ c.
- **Repeat Event**: x* (used to encrypt challenge) equals some xᵢ from pre- or post-challenge oracle queries.
- **CPA Security Bound for Π'**: For Q(n) total queries, Pr[A wins PrivK^{cpa}_{A,Π'}] ≤ 1/2 + Q(n)/2ˡ.
- **PRF-based CPA scheme Π**: KeyGen: k ←\$ {0,1}ⁿ. Enc(k,m): x ←\$ {0,1}ˡ; output (x, F_k(x) ⊕ m). Dec(k,(x,c)): output F_k(x) ⊕ c.
- **CPA Security Theorem for Π**: If F is a secure PRF, then Π is CPA-secure. Proof: Pr[A wins PrivK^{cpa}_{A,Π}] ≤ Pr[A wins PrivK^{cpa}_{A,Π'}] + AdvPRF ≤ 1/2 + negl(n) + negl(n) = 1/2 + negl(n).
- **Reduction Template**: PRF-D acts as challenger in CPA game, querying its own PRF oracle to generate masks. D's coin b maps to which scheme A is effectively attacking.

### Q&A

**Q:** Why is the TRF-based scheme not CPA-secure when the x* used in the challenge coincides with a previous query x?
**A:** If x* = xᵢ for some oracle query on message mᵢ, then adversary already knows f(x*) = cᵢ ⊕ mᵢ (since it knows cᵢ and mᵢ from the oracle response). The challenge ciphertext c* = f(x*) ⊕ m_b. The adversary XORs c* with f(x*) to recover m_b directly. So it wins with probability 1 when Repeat occurs.

**Q:** What is the Repeat event, what is its probability, and how is it used in the CPA proof?
**A:** Repeat is the event that the random x* chosen for the challenge ciphertext matches at least one xᵢ used for any encryption oracle response. Pr[Repeat] ≤ Q(n)/2ˡ (union bound: Q(n) queries, each x* uniform over 2ˡ values). By total probability: Pr[A wins] = Pr[A wins | Repeat]·Pr[Repeat] + Pr[A wins | ¬Repeat]·Pr[¬Repeat] ≤ 1·(Q(n)/2ˡ) + (1/2)·1 = 1/2 + Q(n)/2ˡ.

**Q:** Describe the reduction proving PRF-based Π is CPA-secure.
**A:** PRF-Distinguisher D: (1) D plays the PRF indistinguishability game with a challenger. (2) D acts as challenger in a CPA game against A. (3) When A asks encryption oracle for m, D picks random x, queries oracle for y at x, sends (x, y⊕m) to A. (4) For challenge, D picks random x*, queries oracle for y*, randomly selects b, sends (x*, y*⊕m_b) to A. (5) D outputs 1 iff A correctly identifies b. When challenger uses PRF: ciphertexts follow Π's distribution, A's advantage = AdvPRF(Π). When challenger uses TRF: ciphertexts follow Π' distribution, A's advantage ≤ 1/2 + negl. The gap = Pr[D outputs 1 | PRF] − Pr[D outputs 1 | TRF] = advantage of A against Π minus advantage against Π'. PRF security forces this gap to be negligible → Π is CPA-secure.

**Q:** What are the two drawbacks of the PRF-based CPA scheme, and how do modes of operation address them?
**A:** (1) Ciphertext expansion: ciphertext contains both x and c = F_k(x)⊕m, so |ciphertext| = l+L bits vs |message| = L bits; if l=L, doubling occurs. Modes of operation (CBC, CTR) reduce the overhead to a single IV per message, not per block. (2) Fresh randomness per encryption: generating uniform x for each Enc is expensive. Modes like CTR use a counter (no per-block randomness) or stateful variants reuse the last state as the IV.

**Q:** Why does the proof reduce to the TRF-based scheme, and what mathematical fact closes the gap?
**A:** The only difference between Π and Π' is the nature of the mask-generating function (PRF vs TRF). If Π is not CPA-secure, A has non-negligible advantage over Π. The constructed D achieves the same advantage gap as a PRF distinguisher. PRF security states that no PRF distinguisher can have non-negligible advantage → contradiction. The quantitative bound follows from: AdvCPA(Π) ≤ AdvCPA(Π') + AdvPRF ≤ (1/2 + Q(n)/2ˡ) + negl ≈ 1/2 + negl(n).

---

## Lecture 16: Modes of Operations of Block Ciphers — Part I

### Summary
- **Goal of modes of operation**: Given a length-preserving PRP/PRF F_k:{0,1}^L → {0,1}^L, efficiently and securely encrypt multi-block messages with minimal ciphertext expansion, minimal randomness, parallelism support, and minimal security assumptions.
- **ECB (Electronic Code Book)**: Enc(k,m₁∥…∥mₜ) = F_k(m₁)∥…∥F_k(mₜ). Deterministic, parallel, no ciphertext expansion. NOT CPA-secure: repeated message blocks produce identical ciphertext blocks. Demonstrated via image encryption example.
- **CBC (Cipher Block Chaining)**: Choose random IV = c₀; cᵢ = F_k(mᵢ ⊕ cᵢ₋₁). Decryption: mᵢ = F_k⁻¹(cᵢ) ⊕ cᵢ₋₁. Ciphertext = (c₀, c₁, …, cₜ). F_k must be a PRP (invertible). One extra block overhead. CPA-secure (provable). Does NOT support parallelism. Requires PKCS#5 padding for non-multiple-of-L messages.
- **PKCS#5 padding**: pad with b bytes each of value b (1 ≤ b ≤ L); if no padding needed, add a full block of L bytes each valued L (b=L) to disambiguate.
- **Stateful CBC (reusing last ciphertext as next IV)**: Seemingly efficient, but **NOT CPA-secure**. Adversary knows the next IV in advance (it saw the last ciphertext block), crafts chosen oracle query to cancel the IV, causing a collision with the challenge ciphertext. This was the **BEAST attack** on older TLS versions.
- Key lesson: never modify a cryptographic scheme without a new formal proof.

### Key Definitions & Results
- **ECB Mode**: cᵢ = F_k(mᵢ). Enc = Dec by applying F_k or F_k⁻¹. Not CPA-secure (deterministic). Supports parallelism, no expansion.
- **CBC Mode**: c₀ = IV ←\$ {0,1}^L; cᵢ = F_k(mᵢ ⊕ cᵢ₋₁). Dec: mᵢ = F_k⁻¹(cᵢ) ⊕ cᵢ₋₁. CPA-secure if F_k is a PRP. Ciphertext size = |message| + L (one IV block). No parallelism (sequential dependency).
- **CPA Security of CBC**: If F_k is a PRP, CBC is CPA-secure (proof in Katz-Lindell/Boneh textbooks).
- **PKCS#5 Padding**: Let b = L − (|m| mod L); if b = 0, set b = L. Append b bytes each of value b. Receiver strips last b bytes after verifying they equal b.
- **Stateful CBC Attack (BEAST)**: Adversary knows c₃ (last ciphertext block) which will serve as next IV. Adversary crafts m₄ = IV ⊕ m₁⁰ ⊕ c₃ (choosing a specific message). Then c₄ = F_k(m₄ ⊕ c₃) = F_k(IV ⊕ m₁⁰). Adversary checks if c₄ = c₁ (which equals F_k(IV ⊕ m₁)); equality reveals which plaintext was encrypted.
- **BEAST Attack**: Real-world exploitation of stateful CBC in TLS; demonstrated that even "intuitive" security modifications must be formally proven.

### Q&A

**Q:** Why is ECB mode not CPA-secure, and what is the image encryption example illustrating?
**A:** ECB is deterministic: the same block always encrypts to the same ciphertext under the same key. An adversary submitting m₀ = (A, A) and m₁ = (A, B) can identify which was encrypted by checking if both ciphertext blocks are equal (m₀) or not (m₁). The image example shows that encrypting a black-and-white image with ECB preserves the visual pattern: regions of identical-colored pixels yield identical ciphertext blocks, making the image recognizable even from the ciphertext.

**Q:** Explain the CBC chaining mechanism and why it requires F_k to be a PRP rather than just a PRF.
**A:** In CBC, cᵢ = F_k(mᵢ ⊕ cᵢ₋₁). Decryption requires computing mᵢ = F_k⁻¹(cᵢ) ⊕ cᵢ₋₁. The inverse F_k⁻¹ must be well-defined and efficiently computable, which requires F_k to be a bijection (permutation). A PRF may be a many-to-one function and need not have an inverse. Therefore, CBC requires F_k to be a PRP.

**Q:** Describe the PKCS#5 padding scheme and explain why b cannot be 0.
**A:** b = number of bytes to add so that |padded message| is a multiple of L. Append b bytes each with value b. If b=0 (message already a multiple of L), this is ambiguous: the receiver cannot tell if the last byte b is padding or data. So when the message is already a multiple of L, we set b = L and add a full extra block of L bytes each valued L. Thus b ∈ {1,…,L}. On decryption: read last byte value as b, verify last b bytes equal b, strip them.

**Q:** Describe the BEAST attack on stateful CBC and identify the cryptographic flaw being exploited.
**A:** Setup: sender uses last ciphertext block c₃ as the IV for the next message (stateful variant). Adversary knows c₃. To test if ciphertext block c₁ encrypts m₁⁰, adversary submits oracle query with first block m₄ = IV_original ⊕ m₁⁰ ⊕ c₃. Then c₄ = F_k(m₄ ⊕ c₃) = F_k(IV_original ⊕ m₁⁰). Since c₁ = F_k(IV_original ⊕ m₁), if m₁⁰ = m₁ then c₄ = c₁. The flaw: the adversary knows the next IV (c₃) before submitting its oracle query, so it can choose its query to "cancel" the IV difference — equivalent to an adaptive-IV attack. This violates the requirement that the IV be uncontrollable by the adversary.

**Q:** Compare ECB and CBC modes on the five desirable properties of a mode of operation.
**A:**

| Property | ECB | CBC |
|---|---|---|
| CPA-secure | No | Yes |
| Randomized | No | Yes (random IV) |
| Ciphertext expansion | None | +1 block (IV) |
| Parallelism | Yes (enc+dec) | Dec only (not enc) |
| Minimal security assumption | PRP needed | PRP needed |

---

## Lecture 17: Modes of Operations of Block Ciphers — Part II

### Summary
- **OFB (Output Feedback Mode)**: Generate a pseudo-random pad stream independently of the message. IV = y₀; yᵢ = F_k(y_{i-1}); cᵢ = mᵢ ⊕ yᵢ. Ciphertext includes IV. Pad generation sequential; encryption parallelizable once pad is computed. Requires only PRF (no inverse needed). Stateful variant CPA-secure.
- **CTR (Counter Mode)**: IV = counter; yᵢ = F_k(counter + i); cᵢ = mᵢ ⊕ yᵢ. Both pad generation AND encryption/decryption are fully parallelizable. Random access decryption: to decrypt block i, compute F_k(counter+i) with one PRF invocation. Requires only PRF. Stateful variant CPA-secure.
- **CTR security proof**: Proved in two steps. (1) TRF-based CTR is CPA-secure: winning probability ≤ 1/2 + 2q(n)²/2^L. (2) PRF-based CTR ≈ TRF-based CTR by PRF indistinguishability. Combined: CTR with PRF is CPA-secure.
- **Overlap event analysis**: Pr[counter values for challenge ciphertext overlap with oracle query counter values] ≤ 2q(n)²/2^L. Computed via union bound over q(n) queries, each with q(n) blocks; each query's counter range can overlap in at most 2q(n) ways with challenge counter range.
- CTR mode is the preferred mode in modern protocols due to full parallelism, PRF-only requirement, and stateful CPA security.

### Key Definitions & Results
- **OFB Mode**: c₀ = IV ←\$ {0,1}^L; yᵢ = F_k(y_{i-1}); cᵢ = mᵢ ⊕ yᵢ. Dec: mᵢ = cᵢ ⊕ yᵢ (same pad generation). CPA-secure if F_k is PRF. No padding required. Stateful variant (carry forward last y) also CPA-secure.
- **CTR Mode**: c₀ = counter ←\$ {0,1}^L; yᵢ = F_k(counter+i); cᵢ = mᵢ ⊕ yᵢ. Dec: same. Fully parallelizable. Random-access decryption. CPA-secure if F_k is PRF. Stateful variant CPA-secure.
- **TRF-based CTR Security**: For q(n) queries each of ≤ q(n) blocks, Pr[A wins PrivK^{cpa}_{A,CTR-TRF}] ≤ 1/2 + 2q(n)²/2^L.
- **Overlap Event**: Overlap_i = event that counter values used to encrypt oracle query Mᵢ intersect counter values used for challenge ciphertext. Pr[Overlap_i] ≤ 2q(n)/2^L. Pr[any Overlap] ≤ Σ Pr[Overlap_i] ≤ 2q(n)²/2^L (union bound).
- **Advantage of CTR-PRF**: Pr[A wins CTR-PRF] ≤ Pr[A wins CTR-TRF] + AdvPRF ≤ 1/2 + 2q(n)²/2^L + negl(n) = 1/2 + negl(n).

### Q&A

**Q:** What is the key difference between OFB and CTR in terms of pad generation, and what does it imply for parallelism?
**A:** In OFB, yᵢ = F_k(y_{i-1}): the i-th pad block depends on the (i-1)-th, so pad generation is strictly sequential. In CTR, yᵢ = F_k(counter+i): each pad block depends only on the (fixed) counter and its index i, so all pad blocks can be computed independently in parallel. CTR achieves full parallelism in both pad generation and actual encryption/decryption; OFB achieves parallelism only in the actual message XOR step (after the pad is computed).

**Q:** Why does CTR mode require only a PRF (not a PRP), unlike CBC?
**A:** In CBC, decryption requires computing F_k⁻¹(cᵢ) ⊕ cᵢ₋₁, which requires F_k to be invertible (i.e., a PRP). In CTR, decryption is mᵢ = cᵢ ⊕ F_k(counter+i) — the PRF is only evaluated in the forward direction (the same operation as encryption). Since no inverse is needed, any PRF suffices. This is a weaker and hence more achievable requirement.

**Q:** Prove CPA security of TRF-based CTR mode (sketch).
**A:** Let A make q(n) queries each of q(n) blocks. Define Overlap = event that any counter value used for challenge ciphertext c* coincides with any counter value used for an oracle query. Case 1 (¬Overlap): counter values for c* are fresh; each pad block F(counter*+i) is uniformly random and unseen by A; c* is q(n) independent OTP encryptions → Pr[A wins | ¬Overlap] ≤ 1/2. Case 2 (Overlap): Pr[Overlap] ≤ union bound over q(n) queries × up to 2q(n) overlapping counter values / 2^L = 2q(n)²/2^L. Total: Pr[A wins] ≤ 1/2 + 2q(n)²/2^L = 1/2 + negl(n) (since q(n) is poly and L is poly in n).

**Q:** Explain why the stateful variant of OFB mode is CPA-secure while the stateful variant of CBC is not.
**A:** In stateful OFB, the carry-forward state is the last pad value y_t, used as next IV. Because the pad is generated independently of the message, the adversary learning y_t gives no useful information about future pads: the pad stream is determined by F_k's pseudorandomness, which the adversary cannot predict without knowing k. In stateful CBC, the carry-forward state c_t is the last ciphertext block, which the adversary *can see in the intercepted communication*. Knowing the next IV lets the adversary craft oracle queries that cancel the IV effect, enabling a distinguishing attack (BEAST).

**Q:** What is the random-access decryption advantage of CTR mode?
**A:** To decrypt only cᵢ, compute mᵢ = cᵢ ⊕ F_k(counter + i). This requires exactly one PRF invocation. In OFB, decrypting cᵢ requires computing the entire pad stream y₁, y₂, …, yᵢ sequentially (i invocations). In CBC, decrypting cᵢ requires only F_k⁻¹(cᵢ) ⊕ cᵢ₋₁ (one invocation, though cᵢ₋₁ must be known). CTR's counter-based structure gives O(1) random access to any ciphertext block.

---

## Lecture 18: Theoretical Constructions of Block Ciphers

### Summary
- Two types of PRF/PRP constructions: **theoretical** (provably secure, from OWF; too slow for practice) and **practical** (heuristic, efficient, unproven).
- **Tree construction: PRG → PRF**. Given a length-doubling PRG G:{0,1}ⁿ → {0,1}^{2n}, build a PRF F_k:{0,1}ⁿ → {0,1}ⁿ by a complete binary tree of depth n. Root stores G(k); each node stores G applied to its half of the parent's output. F_k(i) is the value at the leaf reached by traversing the tree as per the binary representation of i. Efficient: only n PRG invocations needed per query. Provably secure via hybrid argument over n+1 tree-hybrids.
- **Feistel Network: functions → permutation**. Given r arbitrary functions f₁,…,f_r:{0,1}ⁿ → {0,1}ⁿ, compose them via Feistel rounds: (Lᵢ, Rᵢ) → (Lᵢ₊₁, Rᵢ₊₁) = (Rᵢ, Lᵢ ⊕ fᵢ₊₁(Rᵢ)). Result: Feistel_{f₁,…,f_r} is always invertible regardless of what f₁,…,f_r are.
- **PRP from PRF via 3-round Feistel**: F^{(3)}_{k₁,k₂,k₃}(L₀∥R₀) with round functions F_{k₁}, F_{k₂}, F_{k₃}. If F is a secure PRF, then F^{(3)} is a secure PRP. (2 rounds insufficient — distinguishable.)
- **SPRP from PRF via 4-round Feistel**: F^{(4)} with 4 independent keys gives a secure SPRP.
- **Grand hierarchy**: OWF → (Goldreich-Levin) PRG → (tree construction) PRF → (3-round Feistel) PRP → (4-round Feistel) SPRP → (modes of operation) CPA-secure encryption. Everything reduces to OWF existence.

### Key Definitions & Results
- **Length-doubling PRG**: G:{0,1}ⁿ → {0,1}^{2n}. Constructible from OWF via Goldreich-Levin.
- **Tree Construction of PRF**: F_k(i) = value at leaf i of complete binary tree of depth n, where each node v stores G applied to the bit of its parent's output selected by the traversal direction. Requires n invocations of G per query. Key size: n bits (= seed of G). Provably secure if G is secure PRG (proof via n+1 hybrid trees T₀,…,T_n).
- **Feistel Round i**: (Lᵢ, Rᵢ) → (Lᵢ₊₁, Rᵢ₊₁) where Lᵢ₊₁ = Rᵢ and Rᵢ₊₁ = Lᵢ ⊕ fᵢ₊₁(Rᵢ).
- **Feistel Invertibility Theorem**: For any choice of round functions f₁,…,f_r (need not be invertible), the composed Feistel function is always invertible. Inversion: given (L_r, R_r), recover (L_{r-1}, R_{r-1}) = (R_r ⊕ f_r(L_r), L_r); repeat.
- **3-round Feistel → PRP**: Using PRF F_k₁, F_k₂, F_k₃ as round functions; key = k₁∥k₂∥k₃ (3n bits); block = 2n bits. Provably a PRP if F is a PRF (Luby-Rackoff theorem).
- **Luby-Rackoff Theorem**: 3-round Feistel with independent PRF round functions is a PRP. 4-round Feistel is an SPRP.
- **2 rounds insufficient**: A 2-round Feistel with PRF round functions is NOT a PRP — distinguishable from TRP.
- **Security hierarchy**: OWF → PRG (Goldreich-Levin) → PRF (tree construction) → PRP (3-round Feistel) → SPRP (4-round Feistel) → CPA-secure encryption (modes of operation).

### Q&A

**Q:** Describe the tree construction for building a PRF from a PRG and explain why it is efficient.
**A:** Given G:{0,1}ⁿ → {0,1}^{2n}, build a complete binary tree of depth n. Root stores G(k) = (k₀, k₁). Left child of root stores G(k₀) = (k₀₀, k₀₁); right child stores G(k₁) = (k₁₀, k₁₁); and so on. F_k(i): traverse from root following bits of i (0 = left, 1 = right); return the n-bit value at the leaf. Efficiency: for each query, only n PRG invocations are needed (one per level along the path from root to leaf) — not the full 2ⁿ-node tree. The tree has 2ⁿ leaves (matching the 2ⁿ possible n-bit inputs) but is computed lazily.

**Q:** Prove that a Feistel network is always invertible regardless of the round functions.
**A:** Given output (L_r, R_r) and round functions f₁,…,f_r: Invert round r: L_{r-1} = R_r (since L_r = R_{r-1}); R_{r-1} = L_r ⊕ f_r(R_{r-1}) = L_r ⊕ f_r(R_r). (Note f_r(R_r) = f_r(L_{r-1}) is computable since L_{r-1} is now known.) Repeat for rounds r-1, r-2, …, 1. At each step, the previous right-half and left-half are uniquely recoverable using only the known current outputs and the public round function. Crucially, f_i need not be invertible; only the structural property of the Feistel network ensures invertibility.

**Q:** Why are 3 rounds (not 2) necessary for a Feistel network to yield a PRP from PRF round functions?
**A:** With 2 rounds and key (k₁, k₂), a distinguisher can detect a structural property: the output L₂ = R₁ = R₀ (just the original right half unchanged from round 1's pass-through) — actually, more precisely, after 2 rounds, the distinguisher can find a relation between inputs and outputs that holds with probability 1 for the Feistel construction but only negligibly for a TRP. Specifically, one can show that a 2-round construction leaks information that allows a distinguisher with advantage close to 1. The third round "mixes" the output sufficiently that no such structural relation is detectable, enabling the Luby-Rackoff security proof.

**Q:** State the Luby-Rackoff theorem and its significance.
**A:** Theorem: If F:{0,1}ⁿ × {0,1}ⁿ → {0,1}ⁿ is a secure PRF, then the 3-round Feistel network F^{(3)}_{k₁,k₂,k₃}:{0,1}^{2n} → {0,1}^{2n} (using F_{k₁}, F_{k₂}, F_{k₃} as round functions) is a secure PRP. Similarly, 4-round Feistel is a secure SPRP. Significance: it provides a provably secure construction of a block cipher from a PRF, completing the theoretical chain from OWF to CPA-secure encryption — everything built from the single assumption that OWFs exist.

**Q:** Outline the full theoretical chain from OWF to CPA-secure encryption.
**A:** (1) OWF f → (Goldreich-Levin) Hard-core predicate hc. (2) OWF + hc → PRG with 1-bit expansion G(s) = (f(s), hc(s)). (3) Sequential composition → length-doubling PRG. (4) Length-doubling PRG → PRF via tree construction (Goldreich-Goldwasser-Micali). (5) PRF → PRP via 3-round Feistel (Luby-Rackoff). (6) PRF → SPRP via 4-round Feistel. (7) PRF/PRP → CPA-secure encryption via CTR/CBC modes of operation.

---

## Lecture 19: Practical Constructions of Block Ciphers — Part I

### Summary
- **Practical block ciphers** are not provably secure; they are designed heuristically. Goal: build an efficient, keyed permutation that behaves like a TRP.
- **Confusion-Diffusion Paradigm** (Shannon): combine small random permutations (confusion, key-dependent choice) with a mixing step (diffusion) over multiple rounds to build a larger, secure-looking keyed permutation.
- **Confusion**: key determines which small permutations are used, hiding the relationship between plaintext and ciphertext from adversaries who don't know the key.
- **Diffusion**: a mixing permutation shuffles bits after each round, ensuring that a single-bit input change propagates to many output bits (avalanche effect).
- **SPN (Substitution-Permutation Network)**: key-independent, publicly known S-boxes; key mixing done by XOR of subkey before S-box application. Rounds = (key mixing → substitution via S-boxes → permutation/shuffling) × r, then final key mixing. F_k is a keyed permutation if S-boxes are invertible.
- **Avalanche Effect**: a 1-bit input change should change a large fraction of output bits. Requires: S-boxes where 1-bit input change causes ≥ 2-bit output change; mixing permutation where each S-box output feeds into multiple S-boxes in the next round.
- **Practical security definition**: the best attack to recover the key from (x, y) pairs (CPA scenario) should require Ω(2^l) computation (same as brute force over the l-bit key space).
- **1-round SPN insecurity**: Without a final key-mixing step, adversary recovers key in constant steps. Even with final key mixing, 1-round SPN with 128-bit key can be broken in 2^64 operations via a meet-in-the-middle-style attack on the two subkeys.
- **Feistel Network** (review): r round functions (need not be invertible); always produces invertible permutation; suitable for building practical block ciphers.

### Key Definitions & Results
- **Confusion-Diffusion Paradigm**: (1) Confusion: key-dependent small permutations (S-boxes or round functions). (2) Diffusion: mixing permutation shuffles output bits so changes propagate. Multiple iterations create a complex, hard-to-invert relationship.
- **SPN Architecture**: r rounds of [AddRoundKey (⊕ subkey) → SubBytes (S-boxes) → Permutation (mixing)] + final AddRoundKey. Subkeys derived from master key via public key-scheduling algorithm.
- **S-box invertibility → SPN invertibility**: If all S-boxes are bijections, the entire SPN is a keyed permutation (proof: each round is invertible; receiver can reverse all r rounds using the master key).
- **Avalanche Effect**: ∀ pairs (x, x') differing in 1 bit, F_k(x) and F_k(x') differ in many bits. Achieved by S-boxes with 1-bit input → ≥2-bit output difference + mixing permutation ensuring each S-box output feeds multiple S-boxes next round.
- **Practical Security**: F_k is practically secure if, given (xᵢ, yᵢ=F_k(xᵢ)) pairs with unknown k, the best attack has complexity Ω(2^l) where l = key length.
- **1-round SPN attack**: Adversary recovers key in O(1) steps if no final key mixing; in O(2^{l/2}) if key = k₁∥k₂ and adversary brute-forces k₂ only (each k₂ candidate uniquely determines k₁).
- **Feistel Network (review)**: r-round Feistel on 2n-bit inputs/outputs using n-bit round functions. Always invertible, round functions need not be bijections.

### Q&A

**Q:** Explain the confusion and diffusion principles as introduced by Shannon.
**A:** Confusion ensures that the relationship between the key and ciphertext is as complex as possible. In SPN, even though S-boxes are publicly known, they operate on input XOR'd with the secret subkey — so the adversary doesn't know the S-box input. Diffusion ensures that each plaintext bit influences many ciphertext bits. This is achieved by the mixing permutation: after each round, bits are shuffled so the output of one S-box becomes input to multiple S-boxes in the next round, propagating any single-bit change widely.

**Q:** Prove that an r-round SPN produces a keyed permutation if and only if all S-boxes are bijections.
**A:** Each round consists of: (1) AddRoundKey: XOR is invertible (XOR again with same subkey). (2) SubBytes: if each S-box is a bijection, substitution is invertible. (3) Permutation: the mixing permutation is publicly known and invertible. Since each round is invertible and the final AddRoundKey is invertible, the entire r-round SPN is invertible (permutation) for any key. Conversely, if any S-box is not a bijection, then the SubBytes step maps multiple inputs to the same output, making the round non-invertible → decryption fails.

**Q:** What is the avalanche effect, and what properties of S-boxes and mixing permutations ensure it?
**A:** Avalanche effect: changing 1 bit of the input should change ~half the output bits. Required S-box property: for any inputs x, x' differing in 1 bit, S(x) and S(x') differ in at least 2 bits. Required mixing permutation property: the output bits of any S-box are spread across the inputs of multiple S-boxes in the next round. Consequence: after round 1, 1 S-box produces ≥2 differing output bits. After mixing, those 2 bits feed into ≥2 different S-boxes in round 2 → ≥4 differing bits. This doubles per round; after sufficient rounds, all output bits differ.

**Q:** Why is a 1-round SPN with a 128-bit key not practically secure?
**A:** The 128-bit key is split into two 64-bit subkeys k₁ (initial mixing) and k₂ (final mixing). An adversary with one (x,y) pair: (1) Brute-force over all 2^{64} candidates for k₂; for each candidate k₂, apply F_k₂⁻¹ after the S-box/permutation stages to obtain a candidate for the output of the initial key-mixing stage. (2) XOR this with x to recover a candidate k₁. (3) Verify. Total complexity: O(2^{64}) — far less than the expected O(2^{128}) brute force.

**Q:** What is the key difference between SPN and Feistel network regarding the round functions?
**A:** SPN requires S-boxes to be invertible (bijections) in order for the overall construction to be an invertible permutation. If even one S-box is not a bijection, decryption becomes ambiguous. Feistel networks impose no invertibility requirement on round functions — they can be arbitrary functions (many-to-one). The Feistel structure itself guarantees invertibility by construction (Lᵢ = R_{i-1} is always recoverable). This makes Feistel more flexible: any function, including non-invertible ones like hash functions, can be used as a round function.

---

## Lecture 20: Practical Constructions of Block Ciphers — Part II (DES and AES)

### Summary
- **DES (Data Encryption Standard)**: designed by IBM/NSA in 1970, US standard 1977. 16-round Feistel network; 64-bit block, 56-bit key; 48-bit round subkeys derived by public key scheduling. No design flaw found; only complaint: small key (56-bit → 2^56 brute force).
- **DES round function**: 1-round SPN applied to the 32-bit right half. Expansion function: 32 bits → 48 bits (16 bits duplicated). Key mixing: XOR with 48-bit round key. Substitution: 8 S-boxes mapping 6→4 bits (non-invertible, 4-to-1). Permutation: mixing permutation. Each S-box output affects 6 S-boxes in the next iteration.
- **DES S-boxes**: 4×16 lookup table; input's outer 2 bits = row, middle 4 bits = column; 1-bit input change → ≥2-bit output change. Each row is a permutation of 0–15.
- **DES weaknesses**: 56-bit key (brute-forceable); 64-bit block (short block length increases collision probability in modes like CTR).
- **Double DES**: key = k₁∥k₂ (112 bits); y = F_{k₂}(F_{k₁}(x)). Broken by **meet-in-the-middle attack** in O(n·2ⁿ) instead of O(2^{2n}): forward brute-force on k₁ to build L-list of (k₁, z=F_{k₁}(x)); backward brute-force on k₂ to build R-list of (k₂, z=F_{k₂}⁻¹(y)); find matching z values.
- **Triple DES**: Variant 1: F_{k₃}(F_{k₂}⁻¹(F_{k₁}(x))), key = k₁∥k₂∥k₃ (3n bits); meet-in-the-middle attack at 2^{2n} → not ideal. Variant 2 (preferred): F_{k₁}(F_{k₂}⁻¹(F_{k₁}(x))), key = k₁∥k₂ (2n bits); best known attack is brute force at O(2^{2n}). Middle inverse for backward compatibility with single DES (set k₁=k₂).
- **AES**: won a worldwide open competition (NIST 1997, winner announced 2000). 128-bit block; 128/192/256-bit keys; 10/12/14 rounds of SPN. Single S-box (not 8 like DES). State = 4×4 byte array. Four operations per round: AddRoundKey, SubBytes, ShiftRows, MixColumns. No practical attack other than key brute force.

### Key Definitions & Results
- **DES**: 16-round Feistel, 64-bit block, 56-bit key, 48-bit round keys. Round function = expansion (32→48 bits) + key XOR + 8 S-boxes (6→4 bits, 4-to-1, non-invertible) + P-box (permutation). 16 rounds necessary (fewer → easy attacks on reduced-round DES).
- **DES S-box property**: 1-bit input change → ≥2-bit output change. Outer 2 bits of 6-bit input → row (4 rows); middle 4 bits → column (16 columns). Each row = permutation of {0,…,15}. Maps 4 inputs to each output (4-to-1).
- **DES Avalanche**: output of each S-box affects 6 S-boxes in next round (via expansion + P-box). Combined with S-box property → good avalanche after 16 rounds.
- **DES complaints**: (1) 56-bit key → 2^56 brute force feasible. (2) 64-bit block → birthday collision probability grows with q²/2^{64} messages.
- **Meet-in-the-Middle Attack on Double DES**: L-list: for all 2ⁿ k₁, compute z = F_{k₁}(x); store (k₁,z). R-list: for all 2ⁿ k₂, compute z = F_{k₂}⁻¹(y); store (k₂,z). Sort both by z; find match. Complexity O(n·2ⁿ); reveals full 2n-bit key.
- **Triple DES Variant 2**: Enc(k₁,k₂) = F_{k₁}(F_{k₂}⁻¹(F_{k₁}(x))). Key = k₁∥k₂ (2n bits). Best attack O(2^{2n}) = O(2^{112} for 3DES). Backward compatible: k₁=k₂ → F_{k₁}(F_{k₁}⁻¹(F_{k₁}(x))) = F_{k₁}(x) = single DES.
- **AES (Rijndael)**: 128-bit block, 128/192/256-bit keys, 10/12/14 rounds. Operations per round: AddRoundKey (128-bit subkey XOR), SubBytes (single S-box on each byte), ShiftRows (cyclic left-shift rows 0,1,2,3 by 0,1,2,3 bytes), MixColumns (invertible linear transform on columns; b differing bytes → 5−b differing bytes in output). Architecture: pure SPN (unlike DES which is SPN+Feistel). Selected by NIST after 3-year open competition.
- **AES MixColumns property**: if b bytes of a column differ between two inputs (1≤b≤4), the output column differs in exactly 5−b bytes.

### Q&A

**Q:** Describe the structure of a DES round function and explain why the S-boxes are non-invertible yet the overall DES is still invertible.
**A:** DES round function (for right half R, 32 bits): (1) Expansion: R expanded to 48 bits by duplicating 16 selected bits. (2) Key XOR: XOR with 48-bit round key. (3) S-boxes: 8 S-boxes each taking 6 bits and outputting 4 bits (4-to-1 → non-invertible). (4) P-box: 32-bit permutation. Overall output: 32 bits. The round function is non-invertible, which is fine because DES uses a Feistel network: the Feistel structure guarantees full invertibility regardless of whether round functions are invertible.

**Q:** Explain the meet-in-the-middle attack on Double DES and state its complexity.
**A:** Attacker has (x, y) where y = F_{k₂}(F_{k₁}(x)), unknown k₁∥k₂. Step 1 (forward): for all 2ⁿ candidates for k₁, compute z = F_{k₁}(x); store all (k₁,z) in L-list. Step 2 (backward): for all 2ⁿ candidates for k₂, compute z = F_{k₂}⁻¹(y); store all (k₂,z) in R-list. Step 3: sort both lists by z; find pairs (k₁, k₂) with matching z — this is the meeting point. Complexity: O(2ⁿ) per brute-force + O(n·2ⁿ) sorting = O(n·2ⁿ). Breaks Double DES with key space 2^{2n} in time only O(2ⁿ), a quadratic gain.

**Q:** Why does Triple DES Variant 2 use F_{k₁}(F_{k₂}⁻¹(F_{k₁}(x))) with an inverse in the middle, and why is it backward compatible with DES?
**A:** Security: using F⁻¹ in the middle is equivalent to using F (since if F is a secure SPRP, so is F⁻¹) — no security difference. Backward compatibility: if we set k₁ = k₂, then F_{k₁}(F_{k₁}⁻¹(F_{k₁}(x))) = F_{k₁}(x) = single DES encryption. This means a software implementation of Triple DES can emulate single DES simply by using k₁ = k₂, with no code modification — essential for transitional systems.

**Q:** Describe the four operations in one round of AES and the role of each.
**A:** (1) AddRoundKey: XOR the 4×4 byte state with a 128-bit round subkey — key mixing for confusion. (2) SubBytes: replace each byte using a fixed public S-box (bijection) — non-linear substitution. (3) ShiftRows: cyclically left-shift row i by i bytes (row 0: no shift; row 1: 1 byte; row 2: 2 bytes; row 3: 3 bytes) — moves bytes across columns for inter-column diffusion. (4) MixColumns: apply an invertible linear transformation to each 4-byte column; ensures that b differing bytes become 5−b differing bytes — strong diffusion within columns.

**Q:** Why is AES considered more trustworthy than DES despite also lacking a formal provable security proof?
**A:** AES was selected through a 3-year open worldwide competition organized by NIST, with submissions from leading cryptographers worldwide. All five finalists were publicly analyzed by the global cryptographic community — the open-competition process aligns with Kerckhoffs's principle (security should not rely on secrecy of the design). After 3 years of scrutiny, no practical vulnerabilities were found in any finalist. This level of rigorous public vetting provides much stronger heuristic confidence than DES, which was designed with NSA involvement but limited public analysis. No practical attack on AES has been reported beyond brute force on the key space.

---

*End of Study Notes — Lectures 11 through 20.*