![Alt text](https://g.gravizo.com/source/svg/custom_mark98?https://raw.githubusercontent.com/wiki/cvut-czm/moodle-filter_linklight/TechnicalDocumentation.md)
<details> 
<summary></summary>
custom_mark98
 graph G {
LinkLight[shape=box];
Filter[shape=box];
PrivacyProvider[shape=box];
Settings[shape=box];
LinkLight -- Filter;
LinkLight -- PrivacyProvider;
LinkLight -- Settings;
  }
custom_mark98
</details>

## Filter
The filter parse text and detect links. Detected links are then processed by logic:
 * Relative links are considered as **internal links**.
 * Links starting with $CFG->wwroot are considered as **internal links**.
 * Rest of them are considered as **external links**.

Then, if some icon is set for the internal/external link in settings, we prepend it to the link text.

## Settings
Settings contain only the selection of icons that should be used for the internal/external links.

### Local settings
Global settings for highlighting can be overwritten in local (course) settings page.

## Privacy provider
This plugin doesn´t use any personal data about users.
