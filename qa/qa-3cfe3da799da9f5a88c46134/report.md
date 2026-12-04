# OMIIST production QA — 2026-12-04

Observed 10:21–10:24 UTC at https://omiist.com. Production returned HTTP 200; deployed HTML references index-BXXk9NTo.js and index-B7_6YkeP.css. A local build of repository main 4d5c70ae8c661e24aa6161186fe3a609df014675 produced those same asset names, but deployment ID and exact release revision were not independently verified. Existing availability incident is in review; monitoring coverage incident needs attention. No earlier application-link defect task was listed.

Desktop 1440×900 and emulated mobile 390×844: page rendered; browser output records links, errors, viewport and Apply Now behavior. Research deep link loaded its heading. Browser reported no page errors or failed requests in the sampled sessions. A mobile initial measurement returned a 495px scroll width, but the follow-up after animation found no offending elements, so it is not reported as a confirmed defect.

## Findings

1. High — Apply Now: scroll to Apply and select Apply Now. Expected an application destination or usable application flow. Actual URL becomes /# and no application flow opens on desktop or mobile. Screenshots: desktop-apply.png and mobile-apply.png; browser-output.txt records URL and href.
2. Medium — Research and partner/contact destinations: select Explore Lab or footer Contact/Partners. Expected the named resource or contact path. Actual destinations are #, returning to the top without the requested information. Browser-output.txt records all affected hrefs; desktop-footer.png shows the links. No message or customer record was submitted.

## Limitations

The product KB and credential helper both show no test credentials; source and visible links expose no sign-in or protected app. Actual authentication, session, protected workflows and their error handling are blocked pending a registered production test account and protected app/fixture path, or confirmation that this public site has no authenticated surface. No production write or submission was attempted. No automated test script is defined; npm run build and npm run lint passed locally. No recent repair revision or deployed release ID was provided, so source-to-deployment equality is not proven. The existing incident was retested only for homepage availability; monitoring coverage was not verified. Physical-device behavior was not tested. No application changes were made.
