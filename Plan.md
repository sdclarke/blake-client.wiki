## [Milestone 1](https://github.com/sdclarke/blake-client/wiki/Milestone-1) - Dummy Client Remote Execution

### Goals
* Execute commands using dummy client
* Are there gains over SHA256?
  * IO usage (total stored, transferred)
  * FindMissing calls/time taken
  * Total time (for client, for workers etc)
  * Cold cache vs warmed-up cache

### Tests
* Different combinations of input and output size
  * Large inputs and/or output will be most interesting results
  * Copying inputs to be outputs
  * Small changes to input to be output

### Implementation - Client
* Client will hash inputs, check for missing blobs, upload them and call
  execute
* Client will need to be configurable to use both BLAKE3ZCC and SHA256
* Client won't do any breaking down/creating manifests
* Client will have set commands and inputs
* Client will need to be able to hash files and directory trees
* Uploading will be done with Bytestream

### Implementation - Storage
* Works for now barring deduplication
  * Need to explore possibilities in that area

### Implementation - Worker
* Worker should be able to only download blobs missing in its cache
* Worker can produce manifests of blobs it creates
* Worker can call FindMissing at block level rather than blob level
  (deduplication, save IO)


## Milestone 2 - Real Client Remote Execution

### Goals
* Run full build with existing build client
* If there are gains in milestone 1 do they translate to real world
  client

### Client Choice
* Bazel may not be optimal due to complexity of codebase
* RECC has smallest codebase
* I have some prior familiarity with BuildStream
  * BuildStream produces the kind of outputs that could see large
    benefit (filesystems, docker images etc.)


## Milestone 3 - Benchmarking

### Goals
* Possibly examine performance at larger scale
  * Over the course of many builds is there some benefit in terms of
    storage used
* Does it perform well or are there issues due to increased complexity
  in storage