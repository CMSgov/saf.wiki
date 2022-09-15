## Export Control IDs and NIST tags

1. Clone your baseline profile: `git clone <profile-git-url>`
2. Run that profile: `inspec json <profile-name> > report.json`
3. Load up the JSON report in [Heimdall](https://heimdall-lite.mitre.org/)
4. Export to CSV with the following fields: `ID, Title, Description, Descriptions, Check, Fix, 800-53 Controls`
5. Export the unique controls using: `NIST SP 800-53 Security and Privacy Control Coverage`

## Outline changes that are needed in the Overlay
1. Open the exported CSVs using MS Excel
2. Open the template (below) to copy contents into


### Notes:
* Top alignment and unwrap text so nothing is missed

### Resources:
Temporary Template: [Win2019NISTControls.xlsx](https://github.com/CMSgov/saf/files/9003741/Win2019NISTControls.xlsx)
