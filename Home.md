bob is a generally intelligent string, size 92K bytes, 1300 lines.
bob solves SAT, #SAT, QBF, #QBF, AllQBFs.
AllQBFs is the problem of producing all valid quantifications, given a specific variable order.

bob uses depth first traversal of exponential space, performing two billion inferences per minute.  three cpu cycles are needed to undo an inference. bob uses decomposition into disjoint components near the end of depth first search, multiplying small numbers of solutions when counting.  

essentially, bob counts membership in sets defined by boolean formulas.  when solving AllQBFs, bob remembers every bit of every satisfying assignment, requiring N*#P space in bits.  after having all satisfying solutions, bob uses a linear in total memory algorithm called qtree (and utree) to transform the entire given set of satisfying solutions into the set of valid quantifications.  when the set of satisfying solutions is complete, then so is the set of valid quantifications.

bob features half clause data structures, k/2 instead of k for k-cnfs, with 2^(k/2) comparing favorably with 2^(k).
bob searches depth first, looking broadly only at structure adjacent to the present assumption in depth first search, invariably the assumptions are height (k/2) structures.  unit propagation over height (k/2) structures is always how the depth first search terminates.  the number of assumptions and number of inferences is minimized, with next assumption always among the consequences of the present assumption.  the majority of computation is in examination of consequences of the present assumption (bobs "now").  all assumptions and inferencing in bob is garbageless.
