UK only access for the survey and SAYT UIs
Title: Make the UK only Cloud Armor rule configurable per environment, and turn it on for the public test

Description

For the public test, the survey and SAYT pages need to be open to people in the UK, not just allow-listed IPs. Cloud Armor already has a UK only rule in the ui-network module, but it's switched off, and it can only be turned on by uncommenting a line in preprod.

Agreed with Dan: make it a setting for each environment, turn it on in sandbox and dev now, and turn it on in preprod in early January, just before the test.

Things to get right:

The SAYT address must be included. The browser calls the SAYT UI directly for each search. The old commented-out preprod line only covered the survey and public-beta-test addresses, so searches would have been blocked.
The rate limit. The rule allows 60 requests a minute per IP. Search as you type sends a request as people type, and people on a shared IP (offices, mobile networks) share the limit. The load tests never hit it, because they ran from an allow-listed IP.
Address matching. The rule only checks that the address starts with one of the listed ones. It should match the whole address.
What to do

Add a cloud_armor_geo_restrict_uk_subdomains list setting to sandbox, dev and preprod. Empty means off.
Sandbox and dev: set it to the survey and SAYT addresses.
Preprod: leave it empty for now.
Fix the address match in the module so it matches the whole address.
Test in sandbox from a UK IP that isn't allow-listed:
The survey and SAYT pages load, and search works.
Typing quickly in SAYT doesn't hit the rate limit. If it does, raise the limit for that environment.
The Themes and Genie pages are still blocked.
Early January: set preprod to the survey, public-beta-test and SAYT addresses, then apply and check.
Acceptance criteria

[ ] UK only access can be set per environment, and is on in sandbox and dev
[ ] From a non-allow-listed UK IP, the survey and SAYT work in sandbox and dev, and other pages are blocked
[ ] Allow-listed IPs still get in as before
[ ] The rate limit has been checked against real SAYT typing, and changed if needed
[ ] Preprod is turned on in early January, before the public test
Note: turning this on opens sandbox and dev's survey and SAYT pages to anyone in the UK, where today only allow-listed IPs can reach them.
