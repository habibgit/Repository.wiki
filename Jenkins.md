Jeg har satt opp jenkins og har kommet fram til to mulige løsninger på hvordan tutorialsene skrevet i POC-10 kan utføres i praksis. Under er fordeler og ulemper for begge.

Automatic building of all pushes in repo (with tags on successful builds):

    Pros:
        - Don't have to bother admin/project lead before every test
        - Every push is tested against the test environment
        - Constant knowledge about status of builds
        - Less hassle
        - Successful builds are tagged and the respective branches are easy to find
    Cons:
        - Could overload server
        - Builds once before merge and once after (minimum two builds for each branch)
        - Results in a large amount of builds
        - Could introduce bugs that would have been caught in QA
        - Needs cleanup in tags as it could result in a large quantity

Automatic building of all approved pull requests

    Pros:
        - Code quality is checked before build
        - Possibility to avoid uneccessary bugs before final test
        - Less builds makes it easier to navigate through history
        - Less stress on the server
        - QA should be run anyway, so why not before the final build

    Cons:
        - Admin/project lead has to check all code before it is tested
        - Requires more work (not as automatic as above)
        - Needs more communication/paying attention to git pull requests
        - Code must be approved before it is tested

Misc:
    - Both have the possibility to send emails (post build) to contributors and/or specific people
    - Both can add tags (Only the top scenario has it implemented at the moment)