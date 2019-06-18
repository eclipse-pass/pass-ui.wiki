In order to test:
1. Login as `nih-user`
1. Do proxy submission on behalf of **Katrina Debnam**
    - Associate with ERIC grant
1. Verify that:
    - Submission contains the ERIC repository
    - Submission does not have external-submissions metadata
    - No click on ERIC link was required
    - The submissions detail page is as above
1. Login as `ed-user`
1. Verify the submissions detail page is as above
1. Approve the submission
1. Verify that
    - Submission does not contain the ERIC repository
    - Submission does contain a external-submissions attribute containing information about the ERIC repository
    - Click on ERIC link was required
    - The submissions detail page after submission is as above