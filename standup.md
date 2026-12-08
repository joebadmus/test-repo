Written for: you, reading it out at stand-up.

**Load testing (all on hold until preprod functional testing is done):**
- **#202, API and OTP sizing for preprod:** approved and ready. On hold so we don't change preprod during functional testing.
- **#209, SAYT UI on 2 instances in preprod:** waiting for review. Same hold after that.
- **#210, vector store fixed at 2 pods in preprod:** waiting for review. Same hold, and it needs a Helm deploy after it's merged.
- **#211, load testing dashboard in preprod:** waiting for review. Same hold, and I'll check the pipeline account can create dashboards before merging.

**Other:**
- **#196, Terraform upgrade to 1.17.2:** still blocked. Platform Engineering haven't added 1.17.2 to the shared binaries bucket yet.
- **cicd #127, NatCen pipeline:** still in draft, on hold until after the NatCen tests.



====
Written for: the team reading these tickets on the board.

**SA-1276: add a closing comment, then close it**

> Closing. The sandbox prep is done: no Cloud Armor allow-list was needed from the VPN, access codes were made for the sandbox runs, Gemini isn't used, and one laptop coped at 50 users and for 60 minutes. The three items left are only needed for the final preprod run, so they've moved to SA-1280.

**SA-1280: add to the description**

> Prep for the preprod run, moved from SA-1276:
> - Set aside a block of preprod access codes for Locust that testers never get. Don't regenerate the codes, as that wipes the testers' set.
> - Agree with Dan whether the WAF stays in preview mode for the run. If it's switched on, it could block Locust.
> - Agree the run window, and let people know before the run.

**SA-1280: add to the acceptance criteria**

> - A set-aside block of preprod access codes is ready for Locust, without touching the testers' codes.
> - The WAF setting for the run is agreed with Dan.
> - The run window is agreed and people are told in advance.
