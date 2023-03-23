### Structure
```
  overlay
  ├── controls
  │   └── overlay.rb
  ├── README.md
  └── inspec.yml
```

### Steps
* Use 'NA Caveats' sheet in the tracker to find baseline control IDs of NIST controls that are not applicable to different system categorizations
* Populate the baseline control ID + NIST control in the `overlay_controls` input according to the system categorization
* Update input values using ERB conditions for system categorizations and the `profile` tag

### Best practices
* Don't forget to account for `ENV['BASELINE'].nil?` conditions for inputs overrides if **Moderate** values are updated


### Templates

<details>
<summary><b>inspec.yml</b></summary>

```yml
name: overlay-profile-name
title: overlay-profile-name
maintainer: CMS SAF Team
copyright: 
copyright_email: saf@cms.hhs.gov
license: Apache-2.0
summary: CMS ARS 5.0 Overlay InSpec Validation Profile for <Component name> <STIG/CIS>
version: <STIG/ CIS version x.x.0>
inspec_version: ">= 4.0"

depends:
  - name: baseline-profile-name
    url: https://github.com/mitre/<baseline-profile-name>/archive/<branch-name>.tar.gz

inputs:
  - name: system_categorization
    desc: "Selected system baseline based on the environment variable"
    type: String
    value: <%= ENV['BASELINE'].nil? ? 'Moderate (Default)' : ENV['BASELINE'] %> 

  - name: org_name
    desc: "Name of the organization running this profile"
    type: string
    value: "CMS"
    profile: baseline-profile-name

    # Example input override
  - name: min_password_length # Baseline Control ID
    desc: "Minimum password length"
    type: Numeric
    <% if ['High-HVA', 'Moderate-HVA', 'Low-HVA'].include? ENV['BASELINE'] %>
    value: 20
    <% elsif ['High', 'Moderate', 'Low'].include? ENV['BASELINE'] || ENV['BASELINE'].nil? %>
    value: 15 # same as the baseline parameter (Feb 2023)
    <% end %>
    profile: baseline-profile-name

  - name: overlay_controls
    desc: 'List of inapplicable controls/requirements in ARS 5.0 based on the system categorization'
    type: Array
    <% if ENV['BASELINE'] == 'High-HVA' %>
    value:
      - "Control ID" # NIST ID
    <% elsif ENV['BASELINE'] == 'High' %>
    value: 
      - "Control ID" # NIST ID
    <% elsif ENV['BASELINE'] == 'Moderate-HVA' %>
    value:
      - "Control ID" # NIST ID
    <% elsif ENV['BASELINE'] == 'Moderate' || ENV['BASELINE'].nil? %> # Default
    value: 
      - "Control ID" # NIST ID
    <% elsif ENV['BASELINE'] == 'Low-HVA' %>
    value:
      - "Control ID" # NIST ID
    <% elsif ENV['BASELINE'] == 'Low' %>
    value:
      - "Control ID" # NIST ID
    <% end %>
```

</details>

<details>
<summary><b>overlay.rb</b></summary>

```rb
overlay_controls = input('overlay_controls')
system_categorization = input('system_categorization')

include_controls '<baseline-profile-name>' do

  ## NIST tags updated due to changes between NIST SP 800-53 rev 4 and rev 5 (https://csrc.nist.gov/csrc/media/Publications/sp/800-53/rev-5/final/documents/sp800-53r4-to-r5-comparison-workbook.xlsx)

  ## PL-9 incorporates withdrawn control AU-3 (2)
  control '<id>' do
    tag nist: ["PL-9"]
  end


  ## Example semantic changes

  control '<id>' do
    title "The MySQL Database Server 8.0 must be configured to prohibit or restrict the use of organization-defined functions, ports, protocols, and/or services."
  end

  ## NA due to the requirement not included in CMS ARS 5.0
  unless overlay_controls.empty?
    overlay_controls.each do |overlay_control|
      control overlay_control do
        impact 0.0
        desc "caveat", "Not applicable for this CMS ARS 5.0 overlay, since the requirement is not included in CMS ARS 5.0"
      end
    end
  end
end

```