## Week of 2020/12/07 - Review

 
- Design experiments to get desired inputs and outputs #1
    - DONE
    - Some small tweaks (see next week)

- Close out following issues with PRs (see above):
    - PRs:
        - https://github.com/sdclarke/blake-client/pull/9
        - https://github.com/sdclarke/blake-client/pull/8
    - https://github.com/sdclarke/blake-client/issues/3
        - DONE
    - https://github.com/sdclarke/blake-client/issues/5
        - DONE
    - https://github.com/sdclarke/blake-client/issues/6
        - DONE



## Week of 2020/12/14 - Todo
- Push work related to bb-worker for BLAKE3 compatability and merge any associated PRs
- Planning for Milestone 2
    - Opening up issues
    - Having rough idea of timescales
- Tweaks to experiments
    - Using `/dev/zero` instead of `/dev/random`
        - Facilitatates reproducibility in experiments + can talk about deduplication performance
        - Affect the number of files being created/used in input root
            - Can test hashing performance compaed to sha256
- Add metrics to client
    - WIP PR: https://github.com/sdclarke/blake-client/pull/10
- Remaining implementation work for: 
    - https://github.com/sdclarke/blake-client/issues/4
- Stretch goal: unit tests:
    - https://github.com/sdclarke/blake-client/issues/11

# Week of 2020/11/30 - Review

- Create wiki pages
    - https://github.com/sdclarke/blake-client/wiki/Weekly
- Push latest code changes in all repositories
    - https://github.com/sdclarke/blake-client/pull/8
        - Uploading blobs for constructing an input root
    - https://github.com/sdclarke/blake-client/pull/9
        - Executing actions once all blobs have been uploaded
- Design experiments to get desired inputs and outputs #1
    - Still to be started
- Make PRs for issues that can be completed
    - See above

# Week of 2020/12/07 - Todo
- Planning for Milestone 2
    - Opening up issues
    - Having rough idea of timescales 
- Design experiments to get desired inputs and outputs #1
- Remaining implementation work for: 
    - https://github.com/sdclarke/blake-client/issues/4
- Add metrics to client
    - WIP PR: https://github.com/sdclarke/blake-client/pull/10
- Close out following issues with PRs (see above):
    - https://github.com/sdclarke/blake-client/issues/3
    - https://github.com/sdclarke/blake-client/issues/5
    - https://github.com/sdclarke/blake-client/issues/6
- Stretch goal: unit tests:
    - https://github.com/sdclarke/blake-client/issues/11

# Week of 2020/11/30
* Create wiki pages
* Push latest code changes in all repositories
* Design experiments to get desired inputs and outputs [#1](https://github.com/sdclarke/blake-client/issues/1)
* Make PRs for completed issues

# Week of 2020/11/23
* Add calls to `Execute` to client
* Add some metrics to the client
* POC run of client executing a command and getting the result