# Sprint 3 verification — December 3, 2026 (America/Chicago)

## Observed live browser checks

The frontend was served at http://localhost:5173 and the API at http://localhost:3000, configured to use the dedicated Atlas database. The user reported a successful health response and initialization; subsequent browser checks were performed through the live frontend.

| Check | Result |
| --- | --- |
| Admin account | admin/admin login succeeded. |
| Lists | Clients, events, and services each initially showed 18 seeded records; pagination worked. |
| Service create | Created Sprint 3 Connection Test; success notification appeared. |
| Persistence | Full browser refresh retained the service; service list count became 19. |
| Service update | Updated its description and reopened details to verify persistence. |
| Viewer account | user/user login succeeded; all three lists and dashboard were readable. |
| Viewer create guards | Direct visits to clientform, eventform, and serviceform returned to the dashboard. |
| Viewer mutation controls | Update Service and Delete Service were disabled in details. This is a UI check; it is not proof of server-side enforcement. |
| Client create | Created Sprint Three Demo with synthetic example.test contact data; verified on page 2 of the client list. |
| Event create | Created Sprint 3 Demo Event dated December 5, linked to Sprint 3 Connection Test. |
| Registration | Registered Sprint Three Demo for Sprint 3 Demo Event; verified both the client event list and event attendee list. |
| Charts | Visually verified attendance bars, including the demo registration, and the clients-by-ZIP doughnut chart. |
| Session | Admin session restored across refresh; viewer session restored on direct protected navigation. |

Three synthetic demo records and their registration remain for the presentation. No seeded records were deleted. Deletion and deregistration were not exercised in this live walkthrough.

## Automated verification

On December 3, 2026, `npm test` passed all 11 backend integration tests and all 6 frontend tests. Backend tests use an isolated temporary local MongoDB, not the Atlas grading database. These tests verify server-side viewer mutation denials, organization isolation, CRUD validation, deletion restrictions, duplicate registration, deregistration, error responses, and CORS. `npm run build` also passed with Vite 6.4.5. This verifies build generation, not a public deployment or a production-preview browser session.

## Startup issue resolved

740 backend dependency files were marked as cloud-only. After the user selected Keep Downloaded in Finder, the count was zero and Mongoose loaded in about 0.2 seconds. Atlas initially could not be reached on the original network; the user then established a working connection. Use an allowed IP/network, and check access when switching networks.

## Outstanding before submission

- Verify a second teammate/grader can connect from an allowed IP and reproduce README setup.
- Keep database credentials private and provide the final environment files through Canvas.
- Restrict the Atlas application database account from the onboarding atlasAdmin role to the necessary project database permissions, then retest.
- Commit/push reviewed source and documentation to the existing Sprint 2 repository. The live-tested working folder is an extracted copy; use the separate sprint3-repo Git checkout to publish reviewed documentation.
- Record the required 10–15 minute group presentation, upload it, and confirm SharePoint access for the class Teams group.
- Submit GitHub link, both actual environment files privately, and accessible SharePoint video link through Canvas. Complete individual peer review when it opens.

No public frontend/backend deployment, instructor acceptance, teammate contributions, deletion tests, or completed video submission is claimed.

# tested it it works
