# Milestone 1

## Tasks

### Client
* Create inputs and establish desired outputs
* Using above definitions, design commands which will give desired
  results
* Make client capable of hashing the inputs
* Make client able to create command and actions it will need to run
* Make client able to establish existence of the blobs it wants in CAS
* Make client able to upload missing blobs to CAS
* Make client able to call Execute and wait for results
* Add some metrics to client
  * Time taken to hash
  * Time taken to find missing blobs
  * Time taken to upload blobs
  * Time taken to execute

Client will be at https://github.com/sdclarke/blake-client

### Storage
* Storage is currently in a state where this should work
* May need to look into allowing for deduplication of blobs uploaded by
  clients to potentially see more benefits over SHA256
  * Should speak to Ed about this, I have a suspiscion it might not be
    entirely necessary but don't know enough about storage set up to be
    sure

Storage will be at https://github.com/sdclarke/bb-storage/tree/blake3zcc

### Worker
* For Blake hashed blobs workers should derive manifests and call find
  missing on each block within the blob, only uploading missing ones
* Need to ask Ed about a point in the ADR about decomposing
  `BlobAccess.Put()` into two flavours as I don't understand it or know if
  it is immediately relevant to this milestone

Worker will be at https://github.com/sdclarke/bb-remote-execution/tree/blake3zcc