# Process — Add a Node (topic / entity / page)

**When:** adding anything to the taxonomy or its equivalent structure.

1. **Run the validity test** (Architecture §1): name the **output** it produces and the **mechanism** that produces it. Can't name both concretely? It's commentary — publish it as such, not as structure. ("A restatement of the topic" is not an output.)
2. **Place it by domain logic only.** One canonical home. Demand data gets no vote on placement. "It's convenient where it is" is not an argument.
3. **Name it for clarity** (slug = the concept's name in the reader's language).
4. **Assign demand separately** (primary keyword → title/H1/summary, per `Content.md`). Slug and keyword are allowed to differ — don't "fix" it.
5. **Check for collisions:** does another node claim the same output? Two nodes claiming one artifact = one of them changes (typically: one *produces* it, the other *consumes* it).
6. **Update `Index.md` facts** (counts) and log a decision entry if the structure changed shape.

**Exit criteria:** validity test passed · single home · no output collision · facts updated · schema-required fields all present.
