# Testing, security and quality

## Automated checks
- W3C HTML validator (validator.w3.org) on `src/index.html`: result: __ errors / __ warnings.
- Lighthouse in Chrome DevTools on the hosted URL: Performance __, Accessibility __, Best Practices __, SEO __.
- Screenshots of the results are saved in `evidence/`.

## Manual user testing
The ten test cases in `tests.csv` were run on a desktop browser and on a phone. Each result with date is in that file.

## Defects and corrections
| ID | Defect | Found by | Correction |
| --- | --- | --- | --- |
| D-01 | In dark mode the active language button had low text contrast | AI review (R-01) and test T-08 | Changed the text colour of the active button |
| D-02 | No favicon, so the browser logged a 404 | AI review (R-02) | Added an empty data-URI icon |
| D-03 | GitHub Pages cannot publish the `/src` folder (wrong AI advice) | Checked while deploying | Added a redirecting `index.html` in the repository root |

## HTTPS, input validation, secrets, authentication, failure handling, backup
- HTTPS: the site is served by GitHub Pages at an https URL (padlock checked).
- Input validation: the site has no input fields, so there is nothing to validate.
- Secrets: none in the repository; I searched it for "password", "token" and "key" (test T-10).
- Authentication: none (`has_auth` is false).
- Failure handling: if `localStorage` is blocked, the site still works and uses the default language.
- Backup: code is in the GitHub repository and in a local copy.
