# Validation record

- Node.js 24.24.0, npm 11.21.3; pinned challenge versions.
- 29 automated tests passed: 27 labeled fixtures plus monotonicity (10,001 fee variants) and equivalent offset checks.
- Independent arithmetic check used Python integers to validate safe-integer overflow fixture.
- 6/6 real authorized MCP rule searches and reads; 6/6 redacted official CLI exports, verifications and citations.
- All 6 archived receipts were independently replayed with the pinned image.
- Three negative checks passed: wrong rule receipt rejected at application gate, tampered image rejected by CLI verify, and tampered image rejected by CLI cite.
- Fresh clean directory installation and replay matched published image bytes (SHA-256 3d1b95ec1ce63ecec0d64ab5febee22adc3430f58a42b13aa85742c2b64fe489).
- The interactive offline demo event-handler test exercised all 27 scenario selections and checked the displayed verdict and receipt link. No native browser or mobile compatibility claim is made.
- Export report: no findings, no private-scope or finding override. Only authored cards were indexed, all other source scopes empty. Checked public-ready files for local paths and personal identifying text; no matches found. Dependencies not bundled.

The result is ready for a human entrant to authorize contribution and publication. No GitHub repository, PR, issue comment, or other external delivery has been created. No claim of prize or receipt from the contest is made.
