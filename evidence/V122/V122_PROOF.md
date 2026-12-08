# V122 local: general threshold orders and exact common-trace closure

## 0. Status and input boundary

This is a continuation of V119_local. The seven previously open scalar IDs 2, 6, 7, 8, 9, 11, 17 are excluded **conditional on the inherited normalized counterexample, scalar-route coverage, D catalogue, obstruction catalogue, and V117 top/half coverage**. The 679-row local ledger has zero open rows. This does not prove the completeness of the global reduction of all families of at most 78 members. No main certificate is issued. The V120/V121 separate working directories are not merged, and no credit from them is counted here. No submission or publication.

The parent archive SHA-256 is `fcb91115e897f42953c4ee9caf2c2d087d75746ff9e5bc2673a355b58d9442d7`. The nested archives for V119, V118 and V117 have respectively 134, 57 and 56 successfully verified manifest entries. The exact copied input bytes match the archives. The 98 remaining D representations have 121 minimal obstructions and 875 top/half identities. Every obstruction alternative for every such identity is included, even when a weaker inherited filter may already reject that alternative. This gives 1,036 inputs.

## 1. Notation and inherited local necessities

Let F be a minimum-cardinality, then minimum-active-support, strict UC counterexample, normalized as in V114. Its cardinality is 2k+1, k<=38. With marker z, A consists of lower rows, H of upper rows with z removed. Suppress the j coordinates J common to H, leaving d=7 variable coordinates. Write h=|H|, D for the physical overlap A intersect H with J suppressed, ell=|D|, and D_i=f_D(i). Let E be the empty-J fibre of A, T its top, y a half-frequency label of E, and e0 the inherited minimum E size. Let g count all full-J lower rows and t=k+1-h-j-g. Let eta be 0 if all j selected lower omission thresholds lie outside E, and 1 if one lies in E. In the latter mode |E|>=k. All D rows are full-J lower rows. E has empty and T, is UC, and has no nonempty row of rank below three. Every A-variable mask lies below max D and stabilizes D, hence every E mask is in the literal stabilizer pool.

By V115, f_A(i)<=k-d for all variable labels. By the V117 minimal frequency obstruction, at least one supplied minimal vector r is dominated by the actual frequency vector, giving f_F(i)>=b_i=k-ell+r_i+D_i for r_i>0, and b_i=0 otherwise. Define S={i:b_i=k}. Let C be S together with every variable w implied on all literal A stabilizers by a label i in S. For every i in T union C, all selected lower thresholds outside E carry i. In exceptional mode C is a subset of T. The required inequalities are:

* f_E(i)<=max(0,k-d-j+eta-D_i);
* f_E(i)+f_H(i)<=k-j+eta-D_i-1[D_i=1] for i in T union C;
* max(1,b_i-(k-d))<=f_H(i)<=h-1;
* if i implies w on the A stabilizer pool, and b_i>0, then
  f_H(w)-f_H(i)+f_E(w)-f_E(i)<=k-b_i+D_i-D_w.

For the last inequality, f_F(w)-f_F(i)<=k-b_i. In A, all i-hits are w-hits. The disjoint D and E contribute D_w-D_i and f_E(w)-f_E(i) to this nonnegative count. Subtraction gives the result. The difference on E is nonnegative. The top-only correction in the joint cap is the strict frequency bound for a one-hit D column proved in V115, not an assumption of the current search. The tag a is a variable with inclusion-minimal H omission threshold and f_A(a)>=ceil(|A|/2). Such a tag exists: A is a smaller nontrivial UC family and has a half-point; a J label has f_A<=k-h<ceil(|A|/2), so a variable is a half-point. A minimal threshold contained in its threshold gives an implied label with at least as many A occurrences. Its H frequency is between d and floor((h-1)/2) by the V115 threshold argument. In its H-positive layer all other variable columns are distinct and nonconstant, by the V119 argument. This is only an additional necessary test.

## 2. General complete order enumeration

For variable i,w define i<=w iff all H rows carrying i carry w. This is a partial order: reflexivity and transitivity follow from implication; antisymmetry follows because identical H variable columns would be identical on A as well (join a distinguishing row to a common H miss) and contradict support minimality. The largest H row R_w omitting w exists by union closure and nonconstancy. It equals the complement of the downset of w, because a variable i is absent from R_w exactly when every i-hit in H is a w-hit. Every H row is an upset. Every A row, hence E and T, is an upset as well: a row containing i and omitting w when i<=w could be joined to R_w, contradicting the implication in H.

If i<=w, the D i-column is a subset of the D w-column. If i is saturated, no strict implication i<=w is possible: it holds in A and H and the full F columns are distinct, so f_F(w)>f_F(i)=k. For each unordered pair of variables, enumerate its three possible comparison states, retaining only strict directions allowed by the D-column containment and saturation exclusions. Retain precisely transitive relations. This covers every actual H implication order. For each order, the required H rows are D, 127, all seven R_w, and their closure under pairwise union and joining with T. The possible H pool is the set of upsets, and the E pool is its intersection with the D-stabilizing masks below T of rank zero or at least three. For every possible tag with minimal R_a, impose the tag-frequency bound. All these steps are necessary, not sufficient.

The 1,036 original inputs are reduced to 158 representatives under literal simultaneous variable permutations of D,T,y,r (preserving k,h,d,j,g,t,eta,ell). The crosswalk stores the actual permutation for each original member; `audit_v122.py` independently checks its exact equality, no duplicates and full coverage. No quotient by merely matching counts is used. The 23 distinct D/saturation catalogues contain 39,539 labelled orders. The primary pair-state catalogue is independently compared, order by order, with an alternative algorithm that starts from the diagonal relation and adds an eligible directed edge, closing transitively by linking all predecessors of its source to all successors of its target. Cycles and newly forbidden edges are rejected. Every allowed order is reachable by adding its own edges; every intermediate closure stays a subset of the target order. The two catalogues agree exactly. `general.cpp` scans all 230,802 order-input pairs. It applies the inherited preserving tests in V118 `threshold_prune.cpp` and `focus_fiber.cpp`, now with general D, obstruction and mode, not the previous special five-row shape. It retains 2,620 tagged states. The independent audit checks the literal order/tag/pool/mandatory-family data of these states, but does not independently replay every inherited pruning rejection.

## 3. Preserving bounds and exact enumeration

For clarity, the local root filtering uses the following necessary conditions. All forced H rows must remain in the H pool, and their number cannot exceed h. An E row must be compatible with every forced H row: its join must be available in the H pool. If an E row is selected, all these joins are forced; exceeding size or frequency caps excludes that E row. If an H row is selected, its joins with forced H rows and T must be available; exceeding size or cap excludes that H row. For the E-image fibres under a selected H row, all E rows mapping to an already forced H row can be retained in a relaxation, but the remaining nonempty fibres require distinct further H rows. Summing the largest available fibre masses under the remaining H size and frequency budgets is an upper bound on the number of compatible E rows (and on their y-hits). A smaller upper bound than the required E size or half-frequency requirement excludes the H row. Iterating these erasures cannot remove an actual completion. Ignoring other compatibility restrictions only weakens these tests.

For every actual E of size >=e0 with a half point y, select exactly e0 of its rows, including 0,T and >=ceil(e0/2) y-hits. This is possible: there are >=ceil(e0/2) actual hits, 0 is a miss and T is a hit. For any nonnegative additive cost on E (including the difference w-not-i when i implies w), the minimum cost of such a selection is a lower bound on the full E cost. Partition the remaining candidates into y-hits Y and misses Z. For n=e0-2 and q=ceil(e0/2)-1, choose v y-hits where max(0,q,n-|Z|)<=v<=min(n,|Y|,cap_y-1). The minimum for v is the sum of the v smallest costs in Y, the n-v smallest costs in Z, and the cost of T. Take the minimum over v; no feasible v means impossible. For H at a partial state with r additional rows needed, choose the r cheapest remaining costs for its lower bound, or the r largest for its upper bound. Signed additive H costs are allowed. Test each individual frequency, all relevant additive subset sums, and the difference inequalities from section 1. At intermediate nodes the implementation may use fewer subset tests, a weaker relaxation; at a full H all subset tests are applied.

The exact upper recursion fixes the root mandatory family and enumerates all optional H rows in strictly descending integer mask order. Each true H has a unique optional sequence. When adding u, its joins with all previously selected H rows must already be selected or equal u: they are >=u and no future optional row can supply a greater missing join. Similarly erase any E candidate e whose join u|e is not selected or equal u. When skipping an optional row u, any E row whose join with an initially mandatory H row equals u is impossible in the later sibling branches. At a complete H also explicitly check all E joins with every initially mandatory H row. Thus every real H,E pair is retained. The tag-positive omission/distinguishing witnesses and H half-point are necessary as proved in the parent. If an H complete state passes the E relaxation, the first program stops and labels it `RELAXATION_SURVIVES`. Such a result is not an exclusion.

The second program tests exact E: start with 0,T, enumerate remaining rows in descending mask order, reject any join with already selected E that is missing and larger than the added row, and enforce the caps and the actual half condition. At every node, the number of required additional rows and y-hits yields a lower bound on each coordinate incidence and nonnegative difference count by subtracting the available misses. If it violates a cap no completion exists. In the minimum-size mode, a feasible E has >=e0 rows; in exact-size mode it has the specified size. Every actual E is covered. A valid pair of H and E under these local tests is merely a local witness; it need not extend to A or F. The 36 literal local witnesses in the second-stage output were independently checked for UC, absorption and all stated frequency necessities.

## 4. New common-trace frequency lemma (normal mode)

This is the new mathematical step that removes the remaining local witnesses. Write Q_i=union of all A rows omitting common label i in J. The j Q_i are distinct. In normal mode they all have nonempty proper J-trace. Let U be the proper nonempty-J lower rows other than Q_i. Let m be the number of inclusion-minimal Q_i, q=j-m. From V114/V115, f_U(i)<=t for every common label and f_U(i)<=t-4 for every nonminimal one. Every nonempty J-trace contains a minimal label: a label i implies any minimum c with Q_c subset Q_i. Every Q_i contains at least m-1 minimal labels: if it omits a minimal label c then Q_i subset Q_c, and minimality among the thresholds forces Q_i=Q_c. Its trace is also nonempty, so it meets at least max(1,m-1) minimal labels. The latter statement for m=1 follows from the nonempty-trace implication, not from the m-1 bound alone.

Fix the actual size e=|E|. Because normal mode has no selected threshold in E, the disjoint decomposition of A into E, the g full-J rows, j thresholds and U gives

    u=|U|=k+t-e.

Call a trace type new when it is the trace of some U row and is not the J-trace of any Q_i. Let L be the number of distinct new trace types, and x the number of U rows of new types. Every nonempty trace contains a common label and that label occurs in at most t U rows, so x<=Lt. The other u-x U rows have a trace equal to a Q_i trace and therefore meet at least max(1,m-1) minimal labels. New-type rows meet at least one minimal label. Thus the minimal-label incidence in U is at least

    W(m,x)=max(1,m-1)(u-x)+x.

The incidence caps give W(m,x)<=m*t and W(m,x)<=j*t-4*(j-m), the latter because total J incidence has that upper bound. For any actual U, its pair (m,x) satisfies these inequalities, 1<=m<=j, 0<=x<=u. It follows that

    L >= L0(e) := min { ceil(x/t) : 1<=m<=j, 0<=x<=u,
                       W(m,x)<=m*t, W(m,x)<=j*t-4*(j-m) }.

If the set of possible pairs is empty there is no actual U. The C++ program checks candidate L by using x=min(u,L*t): W is nonincreasing in x, and for each m this is equivalent to existence of a permissible x<=L*t. The independent Python audit instead enumerates all integer (m,x) and computes the displayed minimum. They agree for every exact-size branch. The relevant t values are positive (8 for ID 6 and 7 for ID 7).

For each new trace type V choose a U row a with that trace. Since T is an actual row of E, a union T is an actual A row of the same proper nonempty trace V. By definition of new it cannot be one of the Q_i; it belongs to U. These rows are distinct for distinct traces, and every one contains every variable in T. Consequently

    f_U(i)>=L>=L0(e)     for every variable i in T.

The families E,D, the j Q_i and U are disjoint in the actual A. All selected thresholds contain T. Counting these disjoint hits and using f_A(i)<=k-d and f_F(i)<=k (or the inherited top-only correction), for i in T,

    f_E(i)<=k-d-j-D_i-L0(e),
    f_E(i)+f_H(i)<=k-j-D_i-1[D_i=1]-L0(e).

This does not depend on any guess about the actual Q_i traces. It is a necessary bound derived from all possible m and x. The implementation subtracts L0 from the previously relaxed E cap max(0,k-d-j-D_i), which is a weaker bound if the untruncated cap is negative, hence safe. It subtracts from the joint cap exactly. For coordinates outside T the old bounds remain. It is essential that this subtraction is made in normal mode only; no exceptional-mode formula is silently used. The remaining 42 states all have eta=0. Enumerate every actual e in [e0,min(|E_pool|,k+t)], and apply the exact cardinality E selection formula with the new caps. The two final node-limit branches are rerun without reaching the higher limit. No complete H passes the E relaxation in any of the 1,128 distinct size cases. This finishes the 42 residual states without needing an E-leaf existence assertion. The stronger condition removes all 36 previous local witnesses as well as their entire containing state spaces, not merely those particular witnesses.

## 5. Execution ledger and scope of independent checks

All commands, actual sources, binaries, logs and exit codes are included. Results:

| Stage | Coverage | Outcome |
|---|---:|---|
| Symmetry and input crosswalk | 1,036 alternatives | 158 representatives |
| Joint order scan | 230,802 order/input pairs | 2,620 tagged states |
| Exact upper / E relaxation | 2,620 states, 13,802,031 nodes | 2,516 excluded; 95 relaxation survivors; 9 limits |
| Exact joint E/H | 104 states, 27,355,967 nodes | 62 excluded; 36 local witnesses; 6 limits |
| Common-trace exact-size split | 42 states, 1,128 distinct size cases | 1,126 initially excluded; 2 limits, both rerun to exclusion |
| Final exact-size coverage | 1,128 distinct size cases | zero surviving H leaves, 6,942,110 nodes on final unique results |

The trace stage executed 10,125,967 nodes in total including repeated/limited runs. The 54 re-executed size rows include the two previously limited rows and other already excluded rows of those same two states; repetitions are not new coverage. The initial failed order-dump compilation and subsequent invalid empty-catalogue check are recorded and not counted. The corrected export and independent comparison succeeded. `audit_v122.py` establishes exact coverage of all reroutes, every size case and every formerly limited case, the literal input crosswalk, inherited input hashes, and the 36 joint witnesses. The alternative catalogue algorithm verifies all 39,539 literal orders; the independent arithmetic enumerates every feasible (m,x) pair for the final size split. A full second implementation of all E/H search and all prior pruning is not claimed in V122; it remains part of the global independent audit obligation.

All 679 rows now have a local exclusion entry, with 672 inherited rather than rerun. The primary result is the conditional local closure of the last seven keys. The global CP20–CP22 unconditional chain, crown enumeration/pruning completeness and global route coverage remain unclosed. The research page could not be edited in the available interface; the gate and this proof are the proposed page update. No main theorem certificate; no English manuscript for submission; no publication or submission.
