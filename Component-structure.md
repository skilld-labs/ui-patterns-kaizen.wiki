# Component Structure 

`/THEMENAME/templates/patterns/(atoms|molecules|...)/`

### Static files:

- a-button.pcss.css -  postcss source.
- a-button.script.js - javascript source
- a-button.ui_patterns.yaml or a-button.sb_patterns.yaml(in case of storybook only pattern) - Main component info file. Contains fields, settings, libraries. Works as entrypoint for Drupal UI_Suite modules and for Storybook
- a-button.stories.js Storybook stories file. 
- package.json - Component metadata, version, dependencies. 

### Generated files:

- a-button.css - generated styles. 
- a-button.js - generated js.
- /libraries/*.(css|js) - Optional. Here appear component external dependencies. 