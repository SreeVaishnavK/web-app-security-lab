# Safe Demo Walkthrough

Use this workflow for a 5-10 minute demonstration in a local lab.

## Before recording

- Confirm written authorization and target scope.
- Use dedicated test accounts and synthetic data.
- Remove credentials, cookies, tokens, and personal data from the demo environment.
- Prepare one benign positive case and one denied negative case.
- Record tool versions and the local lab URL.

## Suggested sequence

1. Explain the application architecture and trust boundaries.
2. Show the relevant HTTP request and response.
3. Explain the security assumption that failed or the control that was applied.
4. Demonstrate the observation on one synthetic account or fixture.
5. Show the source or configuration that needs correction.
6. Apply or describe the fix.
7. Run an authorized regression test.
8. Summarize the limitation and the evidence that supports the conclusion.

## Talking points

- How did authentication differ from authorization?
- What server-side control was missing or weak?
- What evidence distinguishes observation from assumption?
- Why should automated output be manually verified?
- Which test proves the fix works without introducing a new failure?

## Recording hygiene

- Blur IP ranges and internal hostnames if they are not intended for publication.
- Do not include the full browser address bar when it exposes secrets.
- Explain each pause or retry in the narration.
- Store the original private capture locally and publish only a redacted excerpt.
