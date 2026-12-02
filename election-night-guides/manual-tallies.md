# Enter Manual Tallies

{% hint style="info" %}
These steps must be completed by an election manager.
{% endhint %}

To enter tallies manually:

* [ ] Select `Tally` from the side menu
* [ ] Select the `Manual Tallies` tab

<figure><img src="../.gitbook/assets/vxadmin-manual-tallies-tab-empty.png" alt="VxAdmin Tally screen on the Manual Tallies tab with no tallies entered and empty ballot style and method selectors." width="375"><figcaption></figcaption></figure>

* [ ] Enter the "Ballot Style", "Precinct", and "Voting Method" of the ballots being added
* [ ] Select `Enter Tallies`

Repeat this step for any additional ballot styles, precincts, and voting methods.

<figure><img src="../.gitbook/assets/vxadmin-manual-tallies-metadata-selection.png" alt="VxAdmin Manual Tallies tab with a ballot style chosen and the Voting Method dropdown open listing Precinct and Absentee." width="375"><figcaption></figcaption></figure>

* [ ] Enter the "Ballot Count" for the first contest
* [ ] Enter vote tallies for the contest, entering undervotes and overvotes in addition to votes cast for each candidate or option
* [ ] If a vote is for a write-in candidate, select `Add Write-In Candidate` to enter the name found on the ballot and add a tally
* [ ] Select `Save & Next` to proceed to the next contest
* [ ] Repeat these steps for all contests
* [ ] Select `Finish` after entering vote tallies for the last contest

Each contest starts with the "Ballot Count" of the previous contest, so change it only for a contest whose ballot count differs. In a contest where voters can vote for more than one candidate, enter the number of seats as overvotes for each overvoted ballot.

The side panel shows "Votes entered" and "Votes expected" with a status: "Entered votes match expected", or how many votes are too few or too many. Blank fields count as zero, and a contest whose votes don't match can still be saved. Use `Previous` to go back to an earlier contest.

<figure><img src="../.gitbook/assets/vxadmin-manual-tallies-contest.review.png" alt="Edit Tallies contest screen with the Ballot Count and vote counts entered, the votes entered matching the votes expected, and Save and Next" width="375"><figcaption></figcaption></figure>

<figure><img src="../.gitbook/assets/vxadmin-manual-tallies-tab-filled.png" alt="VxAdmin Manual Tallies tab listing the entered tally by ballot style and voting method with its ballot count" width="375"><figcaption></figcaption></figure>

A tally that isn't finished shows how many contests have been entered (for example, "3 of 8 contests entered") or how many contests don't add up. Select `Continue` to open the first contest that isn't entered or doesn't add up, or `Edit` to change a finished tally.
