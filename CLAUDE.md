# Claude instructions for `customfield_picture`

This file is auto-loaded as context whenever Claude works in this plugin's
directory tree. **Fleet-wide standards live in `~/dev/CLAUDE.md`** (coding
style, CI gates, lang-string rules, the `mdl` environment, git rules) — do not
repeat them here. This file keeps only what is true for this plugin.

Plugin context: a Moodle **customfield** field type ("Picture") that stores one
uploaded web image per custom field instance — the value lives in core's
`customfield_data` row (`intvalue`, always 1 once saved) and the image in the
file area `customfield_picture/file/<dataid>` of the instance's context. It is a
**fork of Paul Holden's `customfield_picture`** (Moodle HQ), adopted by the fleet
on 2026-09-05 to hold up to four institutional badges per course for
an institutional theme's enrolment hotsite (four course fields
`brasao_1`..`brasao_4`, provisioned by the theme). It owns no tables and no
capabilities, and implements core's `customfield_provider` privacy interface.
Supports Moodle **4.5 through 5.2** (`$plugin->requires = 2024042200` — the
custom field backup callbacks it implements arrived in 4.4 — and
`$plugin->supported = [405, 502]`). CI is the moodle-an-hochschulen reusable
workflow, one job per supported branch in `.github/workflows/ci.yml` — **update
those jobs when `supported` changes**. Development happens on m502; the repo is
mounted into m405, m501 and m502 at `customfield/field/picture` (see
`~/dev/moodle-dev/plugins.conf`). The default branch is `master` (upstream's).

## Agent orchestration budget (fleet rule, repeated here on purpose)

Section 6 of `~/dev/CLAUDE.md` (`moodle-dev/CLAUDE.fleet.md`) is the authority and says why.
This short copy reaches sessions that do not load that file: cloud sessions and checkouts
outside `~/dev`. Every subagent gets the model and effort of its role from its agent
definition, and none runs on the session model.

| Role | model | effort | agent |
|---|---|---|---|
| Mechanical sweeps, greps, renames, counts, log reading | `haiku` | `medium` | `fleet-sweeper` |
| Checklists against evidence (handoff counts, spec lines against a sweep log, lang lockstep) | `haiku` | `high` | `fleet-checker` |
| Readers, measurers, graders | `sonnet` | `medium` | `fleet-reader` |
| Refuters and verifiers of a blocking finding | `sonnet` | `high` | `fleet-verifier` |
| Well-scoped implementation (established cause, settled design, written recipe) | `sonnet` | `medium` | `fleet-fixer` |
| Non-trivial implementation (open design, several files, long tasks) | `opus` | `medium`, `high` for tier 3 | `fleet-implementer` |
| Consolidators, critics, estimators, ADR and documentation drafters | `opus` | `medium` | `fleet-synthesist` |

- Launch the `Agent` tool with `subagent_type: "fleet-*"`; the definition carries the role's
  model and effort (`mdl claude-setup` installs them). Where they are not installed, pass
  `model` and `effort`. Aliases only; never `fable`; raise an implementer to `high` for a tier-3
  change (SQL, upgrade steps, privacy, web services, authentication, capabilities, file serving),
  to `xhigh` only for a long-horizon task whose prompt says why; never `xhigh`/`max` on Sonnet or
  Haiku.
- No long command inside a subagent: `mdl ci --matrix`, `mdl mutate` and Behat run from the
  main session in a background Bash command; a subagent runs the fast gate its prompt names and
  reports the command with its counts.
- Workflows only on the user's opt-in, every `agent()` with `agentType: 'fleet-*'`, under 10
  agents. Advisor off by default.
- Check once, in proportion: the tests of what you changed once, the tier's gate once on the
  final head, no benchmark or re-run of a passing test unless asked. Checks a rule requires
  (refusal tests, mutation sweep) stay, and a tier-3 change or a bug that is hard to reproduce
  gets as much checking as it needs.
- Do what was asked; list other work worth doing at the end and leave it alone. The same defect
  at a sibling is part of the fix.
- Think independently: another agent's finding or objection is a claim to check against the
  source, not an order, and only the owner authorises a commit, a push or a merge.

## Commands

```sh
mdl ci moodle-customfield_picture --matrix      # every leg GitHub would run (405, 501, 502)
mdl ci moodle-customfield_picture               # one leg (MOODLE_501_STABLE by default)
mdl phpunit m502 customfield_picture            # targeted tests, once mounted
mdl purge m502                                  # after PHP changes that affect output
```

## Code layout

```
lib.php                          customfield_picture_pluginfile(): the 'file' area, gated by the handler's can_view()
classes/field_controller.php     field settings form (maximumbytes) and cleanup of every file when a field is deleted
classes/data_controller.php      form element, draft area load/save, image validation, get_file(), export_value(), backup/restore callbacks
classes/privacy/provider.php     customfield_provider: exports and deletes the stored file with the data row
templates/picture.mustache       the <img> export_value() renders (double stash escapes the plain-spelling alt)
tests/                           PHPUnit: controllers, pluginfile gates, privacy, backup/restore round trip
```

## Architecture gotchas

- **Course backups keep the picture only when the field is visible to the
  user running the backup.** `core_customfield\handler::backup_define_structure()`
  (`customfield/classes/handler.php:606-614`) iterates
  `get_instance_data($instanceid)` WITHOUT `returnall`, so the file annotation
  runs only for fields `can_view()` admits — the data row itself is backed up
  through `get_instance_data_for_backup()`, which does use `returnall`. A field
  with visibility "Nobody" therefore restores as a row with no file, silently,
  on every backup, course copy and import — unless ANY visible picture field
  exists in the same custom field area: the annotation is registered on the
  shared `<customfield>` element by the controller of every visible picture
  field, data or not, and then covers every picture data row of the course
  (measured on m502 with a CLI probe: a hidden field alone on its course lost
  its file only once no visible picture field existed on the site; the test
  creates its control field after the hidden round trip). "Teachers" keeps the
  file whenever the backup runs as someone holding `moodle/course:update`
  (admin included, so automated backups are fine). The RESTORE side is filtered
  the same way (`handler::restore_define_structure()` iterates the visible
  fields), so a consumer that wants hidden fields AND backups has to carry the
  files on both sides: annotate `customfield_picture/file` in its backup plugin
  class, record the old data ids, and in `after_restore_course()` map them onto
  the rows core recreated (those are restored for every editable field) before
  `add_related_files()` - the theme that provisions the badges does exactly that.
  `tests/backup_test.php` pins both behaviours.
- **`pluginfile` refuses "Nobody" fields to everyone, admins included** —
  `course_handler::can_view()` returns false outright for that visibility
  (`course/classes/customfield/course_handler.php:81-90`). A consumer that must
  show such a picture (the theme's hotsite) reads the file through
  `data_controller::get_file()` and serves it on its own route with its own
  checks; `export_value()`'s URL is only usable where core's visibility rule is
  the wanted one.
- **The image check in `instance_form_save()` is the real gate, not the file
  manager's accepted types.** The upload endpoint enforces `accepted_types` from
  a parameter the client sends, `file_save_draft_area_files()` never checks types
  (`lib/filelib.php`, grep the function: no `accepted_types`), and the course web
  services (`core_course_create_courses` / `update_courses`,
  `course/externallib.php:1106-1118`) hand a raw draft id straight to
  `instance_form_save()` with no form in the loop. So every file of the draft
  area must pass `stored_file::is_valid_image()` — web_image MIME type AND
  content GD (or, for SVG, the XML parser) accepts — in both
  `instance_form_validation()` (form error) and `instance_form_save()`
  (exception). An SVG without `viewBox`/`width`/`height` fails that check; the
  error string says so.
- **SVG is served with `Content-Disposition: attachment`** by core's
  `send_file()` (`lib/filelib.php:2536-2538`) and that is wanted: an `<img>`
  still renders it (measured in Chromium) while a direct visit downloads instead
  of executing. Never pass `dontforcesvgdownload`.
- **`intvalue` says nothing about a picture existing.** `instance_form_save()`
  writes 1 whenever the form is saved, with or without a file. Use `get_file()`
  (or `export_value()` being null), never `get_value()`.
- **`maximumbytes` 0 (the "Site upload limit" choice, and a field created
  without the setting) is the site limit, not unlimited**: the upload endpoint
  clamps it with `get_user_max_upload_file_size()`
  (`repository/repository_ajax.php:86-91`).
- **Fields are appended to the end of their category on creation**
  (`customfield/classes/api.php` save path), so a provisioner that creates four
  badge fields in one pass gets them in declaration order; a field added in a
  later release lands last until reordered.
- **`export_value()` renders a Mustache template** (fleet rule: no `html_writer`
  in plugin code) and passes the field name in the PLAIN spelling
  (`get_formatted_name(false)`) because the double stash escapes; the form
  element label keeps the default escaped spelling because core's form template
  prints labels with a triple stash.
- **PHPUnit metadata stays in docblocks** (`@covers` at class level) while
  `supported` includes 405: moodle-cs on the 4.05 leg cannot see attributes.
  The two PHPUnit deprecations on the 5.x legs are that, not a defect.

## Testing notes

The core custom field generator does everything: `create_category()`,
`create_field(['type' => 'picture', 'configdata' => ['visibility' => 2]])`,
`add_instance_data($field, $courseid, 1)`; a picture is a `stored_file` created
directly in `customfield_picture/file/<dataid>` (fixture
`lib/tests/fixtures/gd-logo.png`; SVG fixture
`lib/filestorage/tests/fixtures/testimage_viewbox.svg`). The form path is
exercised through core's `customfield/tests/fixtures/test_instance_form.php`
with `mock_submit()`, as upstream's tests do. The file route is tested through
`customfield_picture_get_file()`, the resolver `customfield_picture_pluginfile()`
wraps: the success path cannot be asserted in-process because
`send_stored_file()` reaches `readfile_accel()`, which drains every output buffer
and writes the bytes to the real output (measured on the 5.2 stack).
The backup round trip copies the helpers of
`customfield/field/textarea/tests/plugin_test.php` (import-mode backup stays
unzipped; general-mode restore with `execute_precheck()`).

## When in doubt

Follow the patterns in existing files. The codebase is internally
consistent — if a new file feels like it matches no existing shape,
re-examine the approach.
