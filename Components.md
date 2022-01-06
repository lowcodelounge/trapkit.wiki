## [Prose](https://designsystem.digital.gov/components/prose/)

### Why
Format a block of running text.

### How
- In the settings (front matter) of a content (markdown) page, add `prose: yes`.
- To remove it, change the setting to `prose: no` or remove it.

### Where
See Article template.

## [Text input](https://designsystem.digital.gov/components/text-input/)

### Why
A text input allows users to enter any combination of letters, numbers, or symbols.

### How
- To add to a content file, enter this line: `{% include text-input.html label="The Label" id="the-label" type="text" %}`.
- The label is the text that appears above the input.
- The id is useful for referring to the input for different interactions.
- The default type is text, but there are other options that affect the behavior of the input:
  - Password
  - Email
  - Phone
  - Date
  - Number

### Where
See Create account template.