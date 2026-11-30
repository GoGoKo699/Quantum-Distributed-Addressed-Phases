# Combining an addressed sign with a collective phase

The addressed gate and the collective phase can act on the same table qubits. This matters when the two operations share a hardware link. The [companion proof](https://github.com/GoGoKo699/Quantum-Tree-Phase-Compilation/blob/7b787b65de7bd6bb06ea214a59a95b23b14461c0/science/fused-addressed-phase.md) gives the complete circuits and cut converses.

## Model

Keep the address and table registers of the [addressed gate](model.md). Let $`W`$ be the total Hamming weight of all table qubits, and set $`\omega=e^{i\pi/4}`$. The joint target applies

```math
(-1)^{Z[A]}\,\omega^{\binom{W}{2}}
```

to each basis input. The circuit uses native CNOTs across tree edges, product-initialized scratch, local gates, measurements, and classical feedforward. A link CNOT can create a Bell pair across that link from two locally prepared qubits. This conversion gives the addressed gate a serial baseline of $`2k`$ native CNOTs per edge, to which the separate collective circuit adds its link count. The joint circuit uses the original data registers throughout, with arbitrary reference systems allowed. All measurement outcomes contribute to the implemented channel.

## One address bit on a tree

When $`k=1`$, write each table as $`(z_v[0],z_v[1])`$. The selected parity is the XOR of all table-zero bits plus $`A(W\bmod 2)`$, with addition modulo two. Thus on a cut with side weights $`w,v`$ and XOR addresses $`a,b`$, the joint cross phase is

```math
\omega^{(w+4a)(v+4b)}.
```

The side-local phase factors can be implemented within their respective groups. The same identity applies recursively at each node. Gather one three-bit residue per edge, combine the child residues with the local data and apply the cross phases where the groups meet. Measuring copied residues in the X basis and correcting their phases clears the copies. The cut proof forces three native CNOTs per edge, and this circuit attains all the edge counts at once. Serial compilation uses four CNOTs across an edge with a single module on one side and five when both sides contain at least two modules.

## Two address bits on a four-module path

With four table qubits per module, the exact link counts along the four-module path are 6, 7, and 6. Serial exact compilation uses seven on every link. Each endpoint coherently copies its two address bits and four table bits into the adjacent module, which handles both registers as local labels. The cut rank forces six CNOTs on either endpoint link and seven on the middle link.

With six CNOTs on each of the three links, the optimal unconditional half-diamond error on this path lies in

```math
\frac{329}{841}\;\le\;\delta_\star\;\le\;\frac{13}{29}.
```

The upper bound uses the addressed lookup on a two-module side in a different way. Its aggregate table and its bitwise complement give opposite signs for every address, so the difference can be supplied by a phase on that side. Group these two tables under one label. The sender needs its aggregate address, its total table weight modulo eight, and the class of its aggregate table. The zero residue has one table class and each of the seven other residues has four. With four addresses this gives 116 attainable labels.

Arrange the labels cyclically. There are 116 windows of 64 consecutive labels, and every label is in 64 of them. The sender uses a measurement whose operator for each window is its projector divided by eight. Given the outcome, the sender computes a six-bit position in that window coherently and copies it to the receiving module. The receiver applies the exact cross phase for labels in the window and measures its copy in the X basis. The sender uses the six reported X outcomes to correct the phase and clear the scratch. The window index is a separate seven-bit classical message.

The resulting channel has an ideal component of weight $`64/116`$ in its Kraus representation. The companion proof evaluates a weighted cut input whose output has 104 squared Schmidt weights of $`8/841`$ and nine of $`1/841`$. A six-gate circuit can capture at most the 64 largest weights. This gives the lower bound for arbitrary protocols in the stated link model. The exact six-gate optimum is open.

## Relation to the addressed-only frontier

The [addressed-only frontier](interactive-tree.md) still gives the exact Bell-pair tradeoff for its gate. Its flat Choi spectrum comes from the Walsh coefficients of the address function. Adding the weight phase produces residue-dependent tables and a different cut spectrum. The combined construction uses this dependence to save hardware link gates while retaining the original registers. The [one simultaneous exchange](simultaneous-exchange.md) results apply to the addressed-only gate under its own classical timing restriction. The circuits described here use interactive messages.
