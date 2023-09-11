Follow this guide to develop an InSpec overlay profile based on [CMS ARS](https://www.cms.gov/research-statistics-data-and-systems/cms-information-technology/informationsecurity/information/acceptable-risk-safeguards-50x) guidance.

### Pre-requisites:
* Ruby ([Video walkthrough](https://www.youtube.com/watch?v=t_ispmWmdjY) | [Quickstart Docs](https://www.ruby-lang.org/en/documentation/quickstart/))
* InSpec Developer Class ([MITRE SAF training](https://mitre.github.io/saf-training/courses/beginner/))

### Research:
* Ensure that there is a [baseline profile](https://saf.mitre.org/#/validate) available that your overlay can depend on
* Verify that the development of an ARS overlay for that baseline hasn't [already been completed](https://github.com/CMSgov/saf/projects/3)

### CMS ARS overlay development:
* [Overlay Tracker Setup](https://github.com/CMSgov/saf/wiki/CMS-ARS-Overlay-Tracker-Setup): Outline the changes required in an Excel workbook using the template
* [Overlay Target Setup](https://github.com/CMSgov/saf/wiki/Overlay-Target-Setup): Spin up target to test your profile against
* [Overlay Development](https://github.com/CMSgov/saf/wiki/CMS-ARS-Overlay-Development): Develop the overlay based on the tracker and test your overlay using your targets

_Note: Please skim through [the best practices](https://github.com/CMSgov/saf/wiki/Best-Practices) before contributing or creating a pull request._