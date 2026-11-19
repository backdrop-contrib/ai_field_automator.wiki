## AI Field Automator

Fill Backdrop fields from other fields, page content, or media. Use it to draft summaries, assign terms, rewrite text, or prepare other field values using rules you set.

## Requirements

Backdrop CMS 1.x, PHP 8.2 or later, and AI, Field UI, and List. Some automator types require additional modules or specific field types.

## Set up and try it

1. Configure a model that supports the operation you need in AI settings.
2. Edit the target field, for example at `admin/structure/types/manage/post/fields/field_summary/edit` if those machine names exist on your site.
3. In **AI Automator**, enable the rule, choose its type, and set the input, prompt, model, and worker mode.
4. Save the rule and test on one item. Review the value before applying the same rule to other content.
5. Open `admin/config/ai/ai-field-automator` to find configured automators.

## Features

- Per-field AI automator configuration in Field UI
- Multiple worker modes: direct, batch, queue/cron, and widget action
- Rule ordering by weight
- Text, scalar, reference, media, structured, search, and domain-specific
  automator types
- Optional async widget-action generation when `ai_async` is enabled

## Worker Modes

- `Direct` runs during save
- `Batch` runs via Backdrop batch processing after form submit
- `Queue/Cron` queues work for cron
- `Widget action` adds a **Generate with AI** button to supported field widgets

## Automator Types

The module includes a broad set of automator types for:

- Text fields
- Numeric, boolean, email, telephone, link, and option fields
- Taxonomy and entity references
- Images, audio, speech, and video workflows
- JSON, metatag, moderation-state, address, office-hours, FAQ, and chart data
- Search API AI vector search and Views extraction

The full type reference is documented in:

- [AUTOMATOR_TYPES.md](https://github.com/backdrop-contrib/ai_field_automator/blob/1.x-1.x/docs/AUTOMATOR_TYPES.md)

## More Documentation

Implementation details and module architecture are documented separately in:

- [HOW_IT_WORKS.md](https://github.com/backdrop-contrib/ai_field_automator/blob/1.x-1.x/docs/HOW_IT_WORKS.md)

Focused Xdebug notes for the `post.field_summary` widget-action automator are in:

- [DEBUGGING_FIELD_SUMMARY.md](https://github.com/backdrop-contrib/ai_field_automator/blob/1.x-1.x/docs/DEBUGGING_FIELD_SUMMARY.md)

## Notes

- Configuration is stored per field, not as standalone config entities
- The module creates an `ai_automator_status` field on bundles that have active
  automators
- For queue/cron workers, choose an explicit text format when needed because
  cron may run as anonymous

## Troubleshooting

- If the automator type is unavailable, check that it supports the target field type and its supporting modules are enabled.
- If **Generate with AI** is absent, check the worker mode and widget support.
- If a queue rule stalls, check cron and pick an explicit text format for formatted output where needed.

When reporting an issue, include the module version, workflow, and any relevant error text. Remove credentials from logs before sharing. [Issue queue](https://github.com/backdrop-contrib/ai_field_automator/issues)
