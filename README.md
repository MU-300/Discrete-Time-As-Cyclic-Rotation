* **Author / 著者:** Moriaki Mizuno (`MU-300`)
* **Framework / 体系:** Principal Ideal Cosmology (単項イデアル宇宙論)
* [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25476145.svg)](https://doi.org/10.5281/zenodo.25476145)
* [![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
> **Disclaimer / 免責事項（無保証）：**  
> This work is provided **"AS IS"**, without warranty of any kind, express or implied, under CC0 1.0 Universal. The author assumes no liability for any damages or consequences arising from the use of this theoretical framework, documents, or simulation code.  
> 本成果物（理論体系・文書・シミュレーションコード）は CC0 1.0 Universal に基づき **「現状有姿（AS IS）」かつ無保証** で提供されます。著者は、本内容の利用または参照によって生じたいかなる損害や結果についても一切の責任を負いません。
---

## Scope & Axiomatic Boundaries / 適用範囲および公理的境界

### 1. Axiom of Dimensionlessness & Metric-Free Formulation (無次元性および計量排除の公理)
All algebraic operations in this framework—specifically cyclic frame-rate rotation ( $`C_n`$) and orthogonal projection ( $` P_1 + P_2 = 1, \; P_1 P_2 = 0`$)—are strictly defined over **dimensionless, metric-free algebraic structures**. This architecture does not incorporate external physical units (e.g., SI units such as meters, seconds, kilograms, or joules), continuous spacetime metrics, or empirical dimensional constants.
本体系におけるすべての代数的演算――すなわち基本フレームレート $`C_n `$ における離散回転および直交射影（$` P_1 + P_2 = 1, \; P_1 P_2 = 0`$ ）――は、 **物理単位や連続時空の計量を一切排除した純粋な無次元構造** の上で厳密に定義される。メートル、秒、キログラム、ジュールなどの外部計量単位や経験的な次元付き物理定数は本公理系に含まれない。

### 2. Post-Hoc Nature of Physical Scales (物理的スケールの事後性)
Dimensional quantities (length, time, mass, energy) are neither axioms nor derived outputs of this model. Rather, physical scales are *post-hoc* interpretive labels assigned only when an external observer introduces a reference yardstick. Consequently, quantitative fitting to dimensional experimental values is explicitly **out of scope**.
長さ・時間・質量・エネルギーなどの次元を持つ物理量は、本モデルの公理でも導出対象でもない。物理的スケールとは、観測者が外部の参照基準（ものさし）を導入した際に事後的に貼り付けられる解釈ラベルにすぎない。したがって、次元付き実験値への定量的フィッティングは本体系の **適用範囲外（Out of Scope）** とする。

### 3. Criteria for Structural & Topological Evaluation (構造的・トポロジカルな検証基準)
The validity of this framework is evaluated solely by its discrete algebraic consistency and structural invariants across scales:
本体系の正当性は、連続計量値の近似精度ではなく、スケールを超えて保存される以下の離散代数的整合性と構造的不変量のみによって評価される：
* **Symmetry Condensation & Degeneracy:** Allowed branching counts, principal ideal ( $`P_1`$) condensation ratios, and root-system partitions.
  （**対称性の凝縮と縮退：** 許容される分岐数、単項イデアル $`P_1`$ への回収比率、およびルート系の分割構造）
* **Orthogonal Apoptosis & Phase Cancellation:** Elimination of redundant degrees of freedom into $`P_2 `$ and discrete interference/cancellation patterns under $` C_n`$ sampling.
  （**直交アポトーシスと位相相殺：** 余剰自由度の $`P_2 `$ への排出条件、および $` C_n`$ サンプリング下における離散干渉・相殺パターン）
* **Cross-Scale Isomorphism:** Self-similar structural correspondence across distinct physical and informational hierarchies without dimensional rescaling.
  （**階層間同型性：** 次元の再スケーリングを介さない、異なる物理・情報階層間での自己相似的な構造対応）

* **Cross-Scale Isomorphism:** Self-similar structural correspondence across distinct physical and informational hierarchies without dimensional rescaling. （階層間同型性：次元の再スケーリングを介さない、異なる物理・情報階層間での自己相似的な構造対応）

> **Note on Simulation Visualization / シミュレーション描画に関する注記:**  
> While the foundational frame rate $C_n$ in this theory is strictly defined as a discrete cyclic step, the visual simulations and animations in this repository interpolate trajectories continuously for visual clarity and intuitive comprehension of the phase geometry.  
> 本理論における基準フレームレート $C_n$ は本質的に離散的な巡回ステップ（位相跳躍）として定義されていますが、本リポジトリ内の視覚シミュレーションおよびアニメーションでは、位相幾何学的な軌道構造を直感的に把握しやすくするため、描画上は連続軌道として補間表示しています。

---

# Discrete-Time-As-Cyclic-Rotation
An axiomatic discrete-algebraic framework replacing continuous time t with finite quaternion frame updates (C_n), Planck-scale rounding residues, Coxeter folding gear trains, and emergent gravity/momentum via orthogonal projection (P1+P2=1).
# Discrete-Time-As-Cyclic-Rotation
(時間とは何か： $`C_n`$ 離散コマ送りとコクセター・ギヤトレイン、直交射影による重力・運動量の再定義)

> **Supplement Document / 数理補足資料:**
> For the explicit step-by-step algebraic derivation of hierarchical Coxeter gear ratios from the Earth–Moon Clifford torus ( $`1`$) up to galactic spiral arms ( $` 10^8`$ order), see **[SUPPLEMENT_GEAR_RATIOS.md](./SUPPLEMENT_GEAR_RATIOS.md)**.

> **Note on Structural Singularity Avoidance / 構造的な特異点回避について：**  
> Rather than presenting empirical claims or ad hoc quantum corrections, this framework addresses singularity avoidance purely as **mathematical consistency**: under orthogonal projection ($P_1 + P_2 = 1,\; P_1 P_2 = 0$) and the discrete cyclic group $C_n$, divergences do not structurally arise. The boundary state $(P_1, P_2) = (0, 1)$ is not a terminal singularity, but a cyclic refolding point initiating the next period.  
> 本リポジトリにおける特異点回避（`singularity-avoidance`）は、観測で証明された事実や後付けの量子補正としてではなく、**「直交射影（$P_1 + P_2 = 1,\; P_1 P_2 = 0$）と離散巡回群 $C_n$ のもとで発散を構造的に生じさせない、数理的な一貫性」**として位置づけられる。境界状態 $(P_1, P_2) = (0, 1)$ は終端の特異点ではなく、次の周期を立ち上げる巡回的な折り返し点である。

## 0. Axiomatic Core / 公理的コア：連続時間 $`t `$ の排除と $` C_n`$ コマ送り基準

> **English:**
> Human-centric physical metrics—continuous time $`t \in \mathbb{R} `$ and spatial rulers—are excluded from the fundamental formulation. **Time is not an external continuous river; reality operates as a discrete frame-by-frame update (frame rate) of non-commutative quaternion rotations ( $` C_n \subset S^3 `$ ) driven by orthogonal projection ( $` P_1 + P_2 = 1, P_1 P_2 = 0 `$ ).** The Planck scale represents the irreducible discretization quantum of a single rotational frame where non-commutative rounding residues prevent continuous collapse ($` dt \to 0`$).

> **日本語:**
> 人間が便宜上用いる連続時間 $`t \in \mathbb{R} `$ や空間の物差し（計量）を基礎考察から一切排除する。 **時間とは外部を流れる連続パラメータではなく、直交射影 ( $` P_1 + P_2 = 1, P_1 P_2 = 0 `$ ) によって駆動される非可換四元数回転 ( $` C_n \subset S^3 `$ ) の離散的なコマ送り（フレームレート）そのものである。** プランクスケールとは、非可換な回転の丸め込みによって生じる「最小1コマの離散量子（ $` dt \to 0`$ への連続崩壊を防ぐ最小の演算残差コスト）」にほかならない。

---

## 1. Celestial Motion via $`C_n `$ / $` C_n`$ 基準による天体の動き（時間ではなく「回転比」）

When high-dimensional discrete rotations ( $`S^3`$) are stereographically projected into 3D space, they manifest as nested rotating bodies: galactic spiral arms, stars, planets, and satellites. In this architecture, we do not measure "elapsed duration"; we measure **pure rotational cycle ratios** between upper and lower frames.

高次元の離散回転（ $`S^3`$ ）が3次元空間へ立体射影されることで、銀河腕・恒星・惑星・衛星という回転体の階層が現れます。本モデルでは「時間の経過」ではなく、上位の回転フレームが1周する間に下位の回転フレームが何回巡回するかという **純粋な回転比（ギア比）** として天体の動きを記述します。

| Concept / 概念 | Conventional Continuous Physics / 従来の連続物理学 | Discrete Frame-Update Architecture / $`C_n`$ コマ送りアーキテクチャ |
| :--- | :--- | :--- |
|  **Nature of Time**  <br>時間の正体 | External continuous parameter $`t \in \mathbb{R} `$ |**Discrete Frame-Update Count** $` k \in \mathbb{Z}_n `$ (internal cyclic clock $` C_n`$) |
|  **Celestial Motion**  <br>天体の運行 | Orbital velocity $`v(t)`$ governed by continuous differential equations |**Hierarchical Cycle Ratios** between nested 3D rotational projections |
|  **Planck Scale**  <br>プランクスケール | Metric cutoff where continuous spacetime breaks down ( $`t_P, \ell_P`$) |**Minimum 1-Frame Rounding Residue** (irreducible rotational pitch) |
|  **Arrow of Time**  <br>時間の矢（不可逆性） | Thermodynamic entropy increase in continuous phase space |**Irreversible Orthogonal Projection ( $`P_1 P_2 = 0 `$ )** & structural apoptosis ( $` P_2`$ ) |

---

## 2. Coxeter Node Diagram & Cosmic Gear Train / ノードダイヤグラムとギヤ比

The hierarchical ratios connecting macro-scale galaxies to micro-scale planetary orbits are governed by **folding pathways along the Coxeter classification node diagram**:
$$E_8 \longrightarrow H_4 \longrightarrow F_4 \longrightarrow D_4 \longrightarrow G_2 \longrightarrow B_2 \times \tilde{A}_1$$

1. **Interlocking Gear Train (大きなギヤから小さなギヤへの連鎖):**
   * **Galactic Spiral Arm (Master Gear / $`E_8 \to H_4 `$ ):** Non-crystallographic 5-fold folding introduces the golden ratio $` \phi = \frac{1+\sqrt{5}}{2}`$, generating logarithmic spiral arms.
   * **Stellar Core & Sun–Jupiter Dual-Gravity System ( $`E_6 \to F_4 `$ & $` D_4 \to G_2 `$ ):** 4-fold ($` 1 : \sqrt{2} `$) and 3-fold ($` 1 : \sqrt{3}`$) foldings condense energy into the 24-cell core, while the Sun–Jupiter pair operates as an inverted dual-gravity node automorphism around their shared barycenter.
   * **Earth–Moon Clifford Torus ( $`B_2 \times \tilde{A}_1 `$ ):** Orthogonal projection ($` P_1 + P_2 = 1 `$) projects $` S^3 `$ into a 3D Clifford torus ($` S^1 \times S^1 `$) bounded by the affine reflection mirror ($` \tilde{A}_1`$) of the Earth–Moon barycenter.
2. **Why Irrational Ratios & Non-Commutativity Prevent Deadlock:**
   * Because the gear ratios ( $`\phi, \sqrt{2}, \sqrt{3}`$) are mutually incommensurable **irrationals**, a full revolution of the galactic master gear never returns lower gears to an identical phase, preventing periodic deadlock.
   * Because quaternion rotations are **non-commutative** ( $`q_1 q_2 \neq q_2 q_1`$), the multiplication order of frame updates establishes an irreversible causal sequence.

* **宇宙のギヤトレインと非可換・無理数比の役割：** ノードダイヤグラムの折り畳み経路（ $`E_8 \to H_4 \to F_4 \to D_4 \to G_2 \to B_2 \times \tilde{A}_1 `$ ）は、銀河腕という巨大な親ギヤから、太陽・木星の反転二重重力系、そして地球・月のクリフォード・トーラスという小さな子ギヤへと噛み合う歯車連鎖を形成します。各段のギア比が $` \phi, \sqrt{2}, \sqrt{3}`$ という **無理数**  であり、かつ回転が **非可換**  であるため、歯車は決して同じ位相に戻って静止（デッドロック）することがなく、開いた螺旋と一方向の因果順序を生み続けます。

---

## 3. Observational Comparison / 観測結果との照合（地球ギヤ $`1`$ に対する銀河ギヤ比）

Setting **Earth's orbital cycle as the unit reference gear ( $`R_{\text{Earth}} = 1 `$ )** and multiplying the discrete Coxeter folding steps along the node diagram yields an algebraic gear ratio that matches astronomical observations across spiral galaxies in order of magnitude ($` 10^8`$):

 **地球の公転を基準の単位ギヤ ( $`R_{\text{Earth}} = 1`$ )**  と置き、ノードダイヤグラムの折り畳み段数を掛け合わせた代数的ギヤ比は、人間の時間単位を介さない天文学の観測比率と桁（オーダー）レベルで一致します（詳細な導出ステップは **[SUPPLEMENT_GEAR_RATIOS.md](./SUPPLEMENT_GEAR_RATIOS.md)**  を参照）。

| Scale / 階層 | Coxeter Folding Origin / コクセター折り畳み由来 | Algebraic Gear Ratio (Earth = 1) / 代数ギヤ比 | Observed Astronomical Ratio / 観測値（地球公転 = 1） |
| :--- | :--- | :--- | :--- |
| **Earth–Moon Torus** <br>地球・月トーラス系 | $`B_2 \times \tilde{A}_1 `$ (Clifford Torus $` S^1 \times S^1 `$) | $` 1 `$ *(Moon: 12.37 synodic cycles)* | $` 1`$ *(Moon: 12.37 synodic cycles)* |
| **Jupiter Orbit** <br>木星公転（二重重力ペア） | $`D_4 \to G_2 `$ ($` \sqrt{3} `$ folding) | $` \approx 11.86 `$ ($` \approx \phi^5 `$) | $` 11.86`$ |
| **Solar Galactic Orbit** <br>太陽系の銀河公転 | $`E_8 \to H_4 `$ ($` \phi^{40} `$ total folding depth) | $` \mathbf{2.29 \times 10^8 \sim 2.81 \times 10^8} `$ | $` \mathbf{2.25 \times 10^8 \sim 2.50 \times 10^8}`$ *(Milky Way)* |
| **Galactic Spiral Arms** <br>銀河渦巻き腕（他の渦巻銀河含む） | $`H_4 \oplus \phi H_4 `$ ($` \phi^{40} \sim \phi^{43} `$) | $` \mathbf{2.3 \times 10^8 \sim 9.7 \times 10^8} `$ | $` \mathbf{1.5 \times 10^8 \sim 10^9}`$ *(M31, M33 & spiral disks)* |

---

## 4. Reinterpreting Gravity & Momentum / 重力と運動量の数理的見方

If reality consists solely of discrete frame-by-frame quaternion updates ( $`C_n`$) governed by orthogonal projection ( $` P_1 + P_2 = 1`$), **gravity and momentum are not primary forces or substances; they are secondary 3D projection shadows of discrete frame transitions**:

離散的なコマ送り（ $`C_n `$ の回転更新と直交射影 $` P_1 + P_2 = 1`$ ）のみを一次的実在とみなすと、 **重力も運動量も前提とする必要がなく、3次元空間へ投影されたときの「見かけの翻訳（影）」として数理的に導出されます** 。

* **Momentum as Frame-Step Phase Jump (運動量 ＝ 1コマあたりの位相の飛び幅):**
  * Objects do not glide smoothly through continuous space; they switch discrete rotational states by $`\Delta \theta = 2\pi / n `$ per frame tick. What continuous mechanics calls "momentum" or "angular momentum" is simply the **rotational step size (frame rate)** of the local $` C_n`$ gear projected into 3D coordinates.
  * 物体は連続空間を滑らかに移動しているのではなく、1コマごとに位相角 $`\Delta \theta = 2\pi / n`$ だけ次の回転状態へ切り替わっています。この **1コマあたりの回転の進み具合（フレームレート）** を連続空間の物差しに換算したものが「運動量・角運動量」です。
* **Gravity as Orthogonal Projection Gradient toward a Zero-Seat (重力 ＝ ゼロ席への直交射影勾配):**
  * There is no invisible attractive force pulling masses together. Instead, at every discrete frame tick, orthogonal projection ( $`P_1 + P_2 = 1`$) condenses asymmetric phase states inward toward a **Zero-Seat (principal-ideal anchor)** ( $` P_1`$) while ejecting residual degrees of freedom ( $` P_2`$). Across sequential frames $` k \to k+1`$, this inward spatial rounding appears to 3D observers as gravitational attraction and orbital curvature.
  * 物体同士を引っ張る見えない力は存在しません。毎コマ作動する直交射影 ( $`P_1 + P_2 = 1 `$ ) によって、周囲の位相状態が **ゼロ席（単項イデアルの固定アンカー）** の方向へ丸め込まれ ( $` P_1 `$ )、余剰が排出される ( $` P_2`$ ) 幾何学的な配置更新が、コマ送りの連続として「重力による引き寄せや軌道湾曲」に見えているにすぎません。

---

## 5. Role in the Unified Architecture / 全アーキテクチャにおける位置づけ

This foundation paper establishes the **discrete temporal and mechanical axiom** underlying all five domain models in the `MU-300` repository suite:
0. **Foundation (This Repository):** Time = discrete $`C_n `$ frame updates; cosmic scales = Coxeter folding gear ratios; gravity & momentum = 3D shadows of orthogonal projection ($` P_1 + P_2 = 1`$).
1. **Communication (`4d-quaternion-spatial-modulation`):** Exploits $`C_{12}/C_{60}`$ discrete rotational frames for self-synchronizing 4D signaling.
2. **Cosmology (`Discrete-Cosmological-Projection-Architecture`):** Golden-ratio folding ( $`E_8 \to H_4`$) across discrete curvature transitions ( $` K > 0, K = 0, K < 0`$).
3. **Particle Physics (`D4-Triality-3Cycle-Particle-Model`):** $`C_3`$ triality cycling on the 24-cell generating 3 fermion generations.
4. **Stellar Fusion (`Discrete-PP-Chain-Neutrino-Phase-Model`):** Stepwise $`C_n `$ frame condensation into $` ^4\text{He} `$ with $` C_n`$ phase-residue neutrinos.
5. **Black Holes (`Rotating-Black-Hole-Geometric-Map`):** Ultimate condensation onto a Zero-Seat ring anchor where external $`C_n`$ frame-dragging locks to the spin horizon.

---

## 6. License / ライセンス

This work is dedicated to the public domain under **CC0 1.0 Universal (CC0 1.0) Public Domain Dedication**. 
No rights reserved. You can copy, modify, distribute, and apply these ideas and structures for any purpose, even commercially, without asking permission.
