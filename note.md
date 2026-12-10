Written for: a Teams message.

Hi Dan, here's what I captured from the sync:

- We're keeping API Gateway for now. It gives us JWT auth and rate limiting, and the plan is still for other surveys to use the API.
- First step is a spike on a lighter spec. The gateway would only check the endpoints and auth, and the API would validate the request bodies with Pydantic. It's tested on a branch in sandbox first, pairing infra with Dominic.
- The spike needs to check four things: the existing endpoints still work, bad requests are rejected properly, new fields can be added without a gateway change, and the API docs can still be viewed.
- Moving the spec updates out of Terraform is on hold until the spike is done.

Happy to be the infra half of the spike if that helps.
