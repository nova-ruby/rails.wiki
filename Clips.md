All the Clips bundled with the extension.

Groups of Clips:
- [Stimulus](#stimulus)

## Stimulus
**Clips for working with the [Stimulus Javascript Framework](https://stimulus.hotwire.dev).**

### Stimulus Controller
Scaffold a new Stimulus controller in JS and derivates.

- name: `Stimulus Controller`
- syntax: `javascript`
- trigger: `stimulus controller`
- content: `import { Controller } from \"stimulus\"\n\nexport default class extends Controller {\n\t${:Code}\n}`

### Stimulus Controller
Scaffold a Stimulus controller reference in HTML and derivates.

- name: `Stimulus Controller`
- syntax: `html`
- trigger: `stimulus controller`
- content: `data-controller=\"${:controller-identifier}\"`

### Stimulus Action
Scaffold a Stimulus action reference in HTML and derivates.

- name: `Stimulus Action`
- syntax: `html`
- trigger: `stimulus action`
- content: `data-action=\"${:event}->${:controller-identifier}#${:actionName}\"`

### Stimulus Action + Option
Scaffold a Stimulus action reference with option in HTML and derivates.

- name: `Stimulus Action + Option`
- syntax: `html`
- trigger: `stimulus action + option`
- content: `data-action=\"${:event}->${:controller-identifier}#${:actionName}:${:option}\"`

### Stimulus Target
Scaffold a Stimulus target reference in HTML and derivates.

- name: `Stimulus Target`
- syntax: `html`
- trigger: `stimulus target`
- content: `data-${:controller-identifier}-target=\"${:targetName}\"`

### Stimulus Value
Scaffold a Stimulus value reference in HTML and derivates.

- name: `Stimulus Value`
- syntax: `html`
- trigger: `stimulus value`
- content: `data-${:controller-identifier}-${:value-name}-value=\"${:value}\"`

### Stimulus Class
Scaffold a Stimulus class reference in HTML and derivates.

- name: `Stimulus Class`
- syntax: `html`
- trigger: `stimulus class`
- content: `data-${:controller-identifier}-${:class-name}-class=\"${:css-class}\"`