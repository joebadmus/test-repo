Written for: you, reading it out at stand-up.

**Load testing (all on hold until preprod functional testing is done):**
- **#202, API and OTP sizing for preprod:** approved and ready. On hold so we don't change preprod during functional testing.
- **#209, SAYT UI on 2 instances in preprod:** waiting for review. Same hold after that.
- **#210, vector store fixed at 2 pods in preprod:** waiting for review. Same hold, and it needs a Helm deploy after it's merged.
- **#211, load testing dashboard in preprod:** waiting for review. Same hold, and I'll check the pipeline account can create dashboards before merging.

**Other:**
- **#196, Terraform upgrade to 1.17.2:** still blocked. Platform Engineering haven't added 1.17.2 to the shared binaries bucket yet.
- **cicd #127, NatCen pipeline:** still in draft, on hold until after the NatCen tests.
