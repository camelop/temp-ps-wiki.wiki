# :construction: below to be revised

- Separate the 6 stages (to parallelize identical pieces of workload)
  1. Prepare rotations
  2. Read indicator tables
  3. Apply elementwise mapping
  4. Run boolean circuit
  5. Extract from aggregator table
  6. Merge ciphertexts
- Opt: preprocess rotations across different subqueries
- Combine aligned local + root merging to save communication between distributed server nodes
