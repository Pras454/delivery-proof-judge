# DeliveryProofJudge

GenLayer Intelligent Contract that adjudicates freelance delivery disputes.
A client creates a case with a brief and an evidence URL; validators fetch
the evidence page, judge it with an LLM under consensus, and record one of
`delivered`, `not_delivered`, or `inconclusive` on-chain.

## Deployed (Studionet, chain 61999)
- Contract: `0xD2f6bA7D779B31a37B900fe0cF524a73CBe62E65`
- Deploy tx: `0xf24a79d0b66721e16ca95645c45dc1dd35b34ffbd3f62e74c3b0b109112ffe47`
- Verified live: case 0 created and resolved to `not_delivered`
  (resolve tx `0x19200ecf008f2aa10f6f5a891b061f4a9b3daf4014fc37c1d796204decef48d8`)

## API
- `create_case(brief, evidence_url) -> case_id`
- `resolve_case(case_id) -> verdict`
- `get_case(case_id)`, `total_cases()`

Evidence is treated as untrusted data; instructions inside the page are
ignored. Only the label is returned from the nondeterministic block, and
validators independently re-judge before agreeing.

AI assistance was used to write this contract.
