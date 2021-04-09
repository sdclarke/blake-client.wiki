# Week of 2021-04-09

## Project writing

### Timelines

- Intro/Chapter 1:
    - Draft sent today (2021-04-09)
    - Feedback for Tues (2021-04-13)
    - Final chapters ready Fri (2021-04-16)

- Chapter 2
    - Data prepration ready for Mon (2021-04-12)
    - Data review Tues (2021-04-13)
    - Draft ready Thurs (2021-04-15)
    - Feedback for Mon (2021-04-19)
    - Final chapter ready Wed (2021-04-21)

- Analysis/Future work
    - Draft ready Mon (2021-04-19)
    - Feedback for Tues (2021-04-20)
    - Final version ready Thurs (2021-04-22)

- Report put together
    - Draft ready Tues (2021-04-20)
    - Final review and project submission Thurs (2021-04-22)

# Week of 2021-03-19

## Todo

- remaining tasks for milestone 1
    - ACTION: Chris to review graphs in presentation before Mon meeting.
    - ACTION: Scott to complete experiments:
        - One more datapoint with different decomposition sizes

## Review
- Remaining tasks for milestone 1
    - Finish up all experiments + interpreted results
        - ACTION: Scott to push (graphs and raw data)
            - DONE: https://github.com/sdclarke/blake-client/tree/newexperiments
            - Merge to master so that we're not working off disparate branches
        - ACTION: Scott to put in set of slides to make sure coherent story is being told.
            - [Slides](https://docs.google.com/presentation/d/1dAYpVTtd8xBJJ6LbaN8JqOHTsXjwE699_FowX0bIaZ4/edit#slide=id.gc759d9ea42_0_29)
            - Scott has run further experiments to further flesh out story
                - Different decomposition sizes
                - Experiments with pre-populated cache with BLAKE3ZCC
            - Remaining experiments:
                - One more datapoint with different decomposition sizes
            - Chris/Scott to have meeting on Monday (2021-03-22) to review M1 graphs.

- Milestone 2:
    - Close out:
        - https://github.com/sdclarke/blake-client/issues/13
        - https://github.com/sdclarke/blake-client/issues/14
        - https://github.com/sdclarke/blake-client/issues/15
            - Still TODO
    - Work for custom client, plan and start work on:
        - https://github.com/sdclarke/blake-client/issues/17
            - Work has already started on this, most of the implementation work required to make the clients upload partial blobs is done in https://github.com/sdclarke/blake-client/tree/decompose
                - Need to provide some CLI options to switch on/off this feature and merge to master.
    - Open issues related to experimental design.
        - Using docker images, changing
            - Base layer vs leaf layer with BLAKE/SHA256
            - Provide interpretations based on knowledge from M1
            - Might be worth considering different 'applications' rootfs,qcow2 images
        - Be good to come up with experimental plan for Monday meeting.

- Outline of report
    - Scott to send today (2021-03-12)

# Week of 2021-03-12
## Todo

- Remaining tasks for milestone 1
    - Finish up all experiments + interpreted results
        - ACTION: Scott to push (graphs and raw data)
        - ACTION: Scott to put in set of slides to make sure coherent story is being told.

- Milestone 2:
    - Close out:
        - https://github.com/sdclarke/blake-client/issues/13
        - https://github.com/sdclarke/blake-client/issues/14
        - https://github.com/sdclarke/blake-client/issues/15
    - Work for custom client, plan and start work on:
        - https://github.com/sdclarke/blake-client/issues/17
    - Open issues related to experimental design.

- Outline of report
    - Scott to send today (2021-03-12)

## Review
- Remaining tasks for milestone 1
    - Set up VM/container for running experiments in controlled environment
    - Finish up all experiments + interpreted results
        - Plenty of interesting data!
        - ACTION: Scott to push (graphs and raw data)
        - ACTION: Scott to put in set of slides to make sure coherent story is being told.
- Milestone 2 work
    - https://github.com/sdclarke/blake-client/issues/13
        - Update with plans moving forward if not using BuildStream
    - https://github.com/sdclarke/blake-client/issues/14
    - https://github.com/sdclarke/blake-client/issues/15
        - Reword to make clear that we're using Recc + mock client
            - Issue gardening, still TODO
    - https://github.com/sdclarke/blake-client/issues/17
        - Continue work on this and report progress in issue.
            - Still TODO
    - Open issues related to experimental design.
        - Still TODO
- Outline of report
    - Complete outline
        - Send to Gareth and Chris
        - Once complete put in Wiki and close issue 18.
        - Still TODO

# Week of 2021-03-05
## Todo

- Remaining tasks for milestone 1
    - Set up VM/container for running experiments in controlled environment
    - Finish up all experiments + interpreted results
- Milestone 2 work
    - https://github.com/sdclarke/blake-client/issues/13
        - Update with plans moving forward if not using BuildStream
    - https://github.com/sdclarke/blake-client/issues/14
    - https://github.com/sdclarke/blake-client/issues/15
        - Reword to make clear that we're using Recc + mock client
    - https://github.com/sdclarke/blake-client/issues/17
        - Continue work on this and report progress in issue.
    - Open issues related to experimental design.
- Outline of report
    - Complete outline
        - Send to Gareth and Chris
        - Once complete put in Wiki and close issue 18.

## Review

- Remaining tasks for milestone 1
    - Scott to update https://github.com/sdclarke/blake-client/issues/16 with data obtained so far.
        - DONE https://github.com/sdclarke/blake-client/pull/12
    - Scott to obtain additional datapoints in more controlled settings.
        - Still need to complete additional experiments and get interpreted results from this.
    - Scott to merge branches from `blake-client` to master e.g. `experiments` branch.
        - DONE https://github.com/sdclarke/blake-client/pull/12

- Milestone 2 work
    - Update milestone 2 issues and close out any work already done.
        - DONE: https://github.com/sdclarke/blake-client/milestone/2
    - Make decision on whether BuildStream implementation is viable.
        - Too many buildbox dependencies to reasonably modify within the timeframe.
        - Move forward with mock client.

- Outline of report
    - Finish outline for review and post up in issue.
        - In progress: https://github.com/sdclarke/blake-client/issues/18



# Week of 2021-02-26
## Todo

- Remaining tasks for milestone 1
    - Scott to update https://github.com/sdclarke/blake-client/issues/16 with data obtained so far.
    - Scott to obtain additional datapoints in more controlled settings.
    - Scott to merge branches from `blake-client` to master e.g. `experiments ` branch.

- Milestone 2 work
    - Update milestone 2 issues and close out any work already done.
    - Make decision on whether BuildStream implementation is viable.

- Outline of report
    - Finish outline for review and post up in issue.

## Review

- Remaining tasks for milestone 1
    - Analysis and figure creation for all data generated
        - Figure 1: Comparison of hashing times between SHA256 + BLAKE3 as a function of blob size
            - Opened up https://github.com/sdclarke/blake-client/issues/16
            - Additional datapoints required.
                - Storage size key, use docker images and make small changes
    - Some tooling required to analyse, so need to push back review of this.
        - Extracting logs from actionResult protobuf and pretty printing output.
        - ACTION: Scott to push to github
            - DONE: https://github.com/sdclarke/blake-client/tree/experiments
       

- Milestone 2 work
    - ACTION: Scott to open up issues
        - DONE: https://github.com/sdclarke/blake-client/issues/17
    - ACTION: Scott to push recc fork to own personal github
        - DONE: https://github.com/sdclarke/recc
    - ACTION: Scott to open issue and report on preliminary results of decomposition of docker images.
        - DONE: https://github.com/sdclarke/blake-client/issues/17

- Outline of report.
    - ACTION: Scott to open up issue
        - Started, still in progress.

- Planning for Milestone 2
    - Opening up issues
        - DONE: https://github.com/sdclarke/blake-client/issues/17
        - Design of experiments to demonstrate use of recc with BLAKE
            - Tie into findings found with milestone 1
        - See if we can make this work with BuildStream
        - If not, fall-back to modelling "buildStream" workloads with dummy client.
    - Having rough idea of timescales
        - Approximately 3 weeks (at 30% time)
        - 2 weeks for implementation work
        - 1 week for experiments
        - Ensure that you do experiments as you go along!
- Planning for Milestone 3
    - Opening up issues
        - Still TODO
    - Having rough idea of timescales
        - Earmarked 1 week of work (at 30% time)


# Week of 2021-02-19
## Todo

- Remaining tasks for milestone 1
    - Analysis and figure creation for all data generated
        - Figure 1: Comparison of hashing times between SHA256 + BLAKE3 as a function of blob size
            - Beginning to see differences at highest blob size
            - ACTION: Scott to get additional datapoints at higher blobsize
            - ACTION: Let's get more metrics to show differences
                - Storage size key, use docker images and make small changes
    - Some tooling required to analyse, so need to push back review of this.
        - ACTION: Scott to push to github
        - Extracting logs from actionResult protobuf and pretty printing output.

- Milestone 2 work
    - ACTION: Scott to open up issues
    - ACTION: Scott to push recc fork to own personal github
    - ACTION: Scott to open issue and report on preliminary results of decomposition of docker images.

- Outline of report.
    - ACTION: Scott to open up issue

- Planning for Milestone 2
    - Opening up issues
    - Having rough idea of timescales
- Planning for Milestone 3
    - Opening up issues
    - Having rough idea of timescales

## Review

- Remaining tasks for milestone 1
    - Not managed to do this yet (see last week's notes)
    - Pushed to TODO for this week.

- Milestone 2 work
    - Not managed to open up issues yet (see last week's notes
        - pushed to TODO for this week.
    - However was not successful with ctags, probable bug in BLAKE3 implementation on client and/or server. Was successful with SHA256.
        - Down to collisons between mapping of digests to blobs
        - Fixes in place and now all works \o/
        - ACTION: Scott to push fork to own personal github
    - Started looking at decomposition of docker images to approximate client behaviour during uploads.
        - ACTION: Scott to open issue and report on preliminary results.

- Outline of report.
- Planning for Milestone 2
- Planning for Milestone 3
    - All still TODO

- Met with Gareth
    - Discussed report
    - Discused remaining work todo and deadlines


# Review - 2021-02-12

- Remaining tasks for milestone 1
    - Analysis and figure creation for all data generated
        - Figure 1: Comparison of hashing times between SHA256 + BLAKE3 as a function of blob size
            - Beginning to see differences at highest blob size
            - ACTION: Scott to get additional datapoints at higher blobsize
            - ACTION: Let's get more metrics to show differences
                - Storage size key, use docker images and make small changes
    - Some tooling required to analyse, so need to push back review of this.
        - DONE.
        - ACTION: Scott to push to github
        - Extracting logs from actionResult protobuf and pretty printing output.

- Discovery of mechanism to speed up hashing mechanism (50% improvements, faster than using sha256 in most cases)

- Milestone 2 work
    - Managed to work with recc!!!
    - Successfully built libcyaml
    - However was not successful with ctags, probable bug in BLAKE3 implementation on client and/or server. Was successful with SHA256.
    - ACTION: Scott to open up issues (see below)

- Outline of report.
    - ACTION: Scott to open up issue

- Planning for Milestone 2
    - Opening up issues
    - Having rough idea of timescales
- Planning for Milestone 3
    - Opening up issues
    - Having rough idea of timescales

- Aim to get all planning complete for 19th Feb

- Meet with Gareth ASAP afterwards
    - Meet with Gareth
        - Discuss milestone 1 results
        - Work done so far.
        - Report
        - Milestone 2 + 3 plans.
        - Scott to arrange.

# Week of 2021-02-03
## Todo

- Plan and schedule
    - 23rd Mar feature freeze (internal deadline)
    - 16th Apr Codefreeze
    - 23rd Apr report deadline
    - Report 15000 words

    - Remaining tasks for milestone 1
        - Analysis and figure creation for all [data generated](https://github.com/sdclarke/blake-client/pull/12)

    - Meet with Gareth
        - Discuss milestone 1 results
        - Work done so far.
        - Report
        - Milestone 2 + 3 plans.
        - Scott to arrange.

    - Outline of report.

    - Planning for Milestone 2
        - Opening up issues
        - Having rough idea of timescales

    - Planning for Milestone 3
        - Opening up issues
        - Having rough idea of timescales
## Review - 2021-02-05
   * Remaining tasks for milestone 1
       * Analysis and figure creation for all data generated
           * Some tooling required to analyse, so need to push back review of this.
           * Have it ready for 9th Feb

- Discovery of mechanism to speed up hashing mechanism (50% improvements, faster than using sha256 in most cases)
   * Outline of report.
   * Planning for Milestone 2
       * Opening up issues
       * Having rough idea of timescales
   * Planning for Milestone 3
       * Opening up issues
       * Having rough idea of timescales

- Aim to get all planning complete for 12th Feb

- Meet with Gareth ASAP afterwards
   * Meet with Gareth
       * Discuss milestone 1 results
       * Work done so far.
       * Report
       * Milestone 2 + 3 plans.
       * Scott to arrange.



# Week of 2021-01-11
## Todo

- Push all remaining work and ensure it is in github
    - bb-worker BLAKE 3 compatability
    - Client metrics
    - CLI support for experiments

- Update wiki for changes to experiment design (see 2020-12-14 notes)

- Plan and schedule
    - Remaining tasks for milestone 1
      - Experiment design

    - Planning for Milestone 2
      - Opening up issues
      - Having rough idea of timescales

    - Planning for Milestone 3
      - Opening up issues
      - Having rough idea of timescales

## Review

- Push all remaining work and ensure it is in github (DONE)
    - bb-worker BLAKE 3 compatability
        - https://github.com/sdclarke/bb-remote-execution/tree/blake3zcc
    - Client metrics
        - https://github.com/sdclarke/blake-client/pull/10
    - CLI support for experiments
        - https://github.com/sdclarke/blake-client/pull/12

- Update wiki for changes to experiment design (see 2020-12-14 notes) (DONE)
    - Changes made in place at https://github.com/sdclarke/blake-client/wiki/Milestone-1-Experiments

- Experiments for milestone 1 have been carried out.
    - https://github.com/sdclarke/blake-client/pull/12
    - Analysis and figure creation still TBD


# Week of 2020/12/14
## Todo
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

## Review

- Push work related to bb-worker for BLAKE3 compatability and merge any associated PRs
    - Work done, but still need to have this on github.

- Planning for Milestone 2
    - Opening up issues
    - Having rough idea of timescales
        - Still Todo

- Tweaks to experiments
    - Using /dev/zero instead of /dev/random
        - Facilitatates reproducibility in experiments + can talk about deduplication performance
        - Affect the number of files being created/used in input root
            Can test hashing performance compaed to sha256
                - Still Todo wiki needs to be changed.
    
- Add metrics to client
    - WIP PR: https://github.com/sdclarke/blake-client/pull/10
    - Done, just needs pushing and merging.    
    Remaining implementation work for:
    - https://github.com/sdclarke/blake-client/issues/4
    - Done, just needs PR up, pushed and merged.    
    Stretch goal: unit tests:
        - https://github.com/sdclarke/blake-client/issues/11
        - Still TODO

# Week of 2020/12/07
## Todo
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

## Review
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

# Week of 2020/11/30
## Todo
* Create wiki pages
* Push latest code changes in all repositories
* Design experiments to get desired inputs and outputs [#1](https://github.com/sdclarke/blake-client/issues/1)
* Make PRs for completed issues

## Review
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


# Week of 2020/11/23
* Add calls to `Execute` to client
* Add some metrics to the client
* POC run of client executing a command and getting the result