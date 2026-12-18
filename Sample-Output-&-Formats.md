> **English** · [[Español|Visualización-de-resultados]]

# Sample Output & Formats

Running `scratch-dups` against the bundled sample files in `data/` produces the following outputs.

## Text Output (default)

```bash
scratch-dups data/test.sb3 -i --min-blocks 6
```

```text
*** STARTING ANALYSIS ***

=== FILE: test.sb3 ===
Minimum blocks threshold: 6
Ignoring trivial blocks: True
  Total blocks:                 11077
  Total scripts:                1245
  Total sprites:                96
  Total ignored blocks:         5745
  Intra-sprite duplicates:      145
  Project-wide duplicates:      550
  Custom block definitions:     24
  Custom block calls:           24

-- Intra-sprite top patterns (unique: 41) --
  22x -> control_if | sound_play | data_changevariableby | control_repeat | motion_movesteps | control_wait
  18x -> event_whenbroadcastreceived | control_forever | control_if | data_changevariableby | control_repeat | motion_movesteps | control_wait
  ...

-- Project-wide top patterns (unique: 94) --
  28x -> event_whenbroadcastreceived | control_forever | control_if | motion_movesteps | data_changevariableby | control_wait
  ...

-- Clustering --
  (Cluster exemplar and members when installed with .[clustering])

*** ENDING ANALYSIS ***
```

## CSV Output (batch analysis)

```bash
scratch-dups data/test_projects.zip -i --format csv
```

```csv
file,min_blocks,ignore_enabled,total_blocks,total_scripts,total_sprites,total_ignored,intra_sprite_duplicates,project_wide_duplicates,custom_blocks,custom_block_calls,error
490593149.json,6,True,55,8,4,17,0,0,4,5,
490593198.json,6,True,2148,215,20,1290,12,29,92,296,
490593289.json,6,True,3681,397,54,1836,10,61,76,176,
```

## JSON & HTML Outputs

- `--format json` exports the full structured report (`summary`, `intra_sprite_duplicates`, `intra_sprite_duplicates_by_sprite`, `project_wide_duplicates`, `intra_sprite_stats`, `project_wide_stats`, and `clustering`).
- `--format html` generates a clean, self-contained HTML summary table suitable for sharing with educators or evaluators.

---

## License

Licensed under the [MIT License](https://github.com/felipsandoval/duplicatescripts-scratch/blob/master/LICENSE).