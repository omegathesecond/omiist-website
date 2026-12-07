# Omiist production QA — 2026-12-07

Status: blocked. Observed at approximately 01:54 UTC.

- https://omiist.com returned HTTP 200 from the worker host. Chrome loaded the page and exposed the research, about, programs and apply sections in its accessibility tree. This establishes reachability, not complete workflow correctness.
- The product knowledge base registers the public site and partnership-research workflow. `omevision-testcreds omiist-website` returned “no test credentials configured”. No production sign-in or protected journey was verified. The reviewed source is a public single-page React site; its presence does not establish that a protected application exists.
- Source checkout: 4d5c70ae8c661e24aa6161186fe3a609df014675. The serving deployment revision was not established; source SHA is not asserted as the live release.
- No test script is declared in package.json. Dependencies were not installed and build/lint were not run. Mobile layout, form validation, API errors, full navigation, accessibility and recent repair regressions were not sufficiently exercised. No production mutation was attempted.

Requirement for completion: identify the production protected application and provide its dedicated production test account and safe fixture paths, or have the QA coordinator clarify how the mandatory protected-workflow criterion applies to this public-only website. Supply the serving deployment revision and complete the remaining browser coverage. No product defects are asserted on this limited sample.
