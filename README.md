# Notification Event Analysis Toolkit

Version 1.1.0. A descriptive analysis and SVG rendering program for staged
notification-event exports. Groups, category labels, observation dates and
dataset size are obtained from external data. The program does not contain
research data or depend on a particular publication.

## Package contents

The program ZIP contains Python scripts and this README only. Data, generated
results, precomputed reference values and configuration JSON files are not
bundled. Every functionality comment and docstring is written in English.

| Script | Purpose | How it is used |
|---|---|---|
| `run_analysis.py` | Coordinates reading, aggregation, independent checks, tables, SVG figures and result packaging. | Main entry point; accepts a CSV or data ZIP and returns a result ZIP. |
| `render_figures.py` | Redraws selected figures from a verified result archive. | Run after changing visual settings; event aggregation is reused. |
| `settings.py` | Holds program version, dependency versions, analysis defaults and central visual settings. | Edit defaults here or supply user overrides through `--config`. |
| `io_utils.py` | Reads CSV/data ZIP input, resolves column aliases, validates timestamps and stages, and records provenance. | Called by the analysis and archive tools. It never executes files from a data ZIP. |
| `analyse_events.py` | Computes counts, operational proportions, participant/day/period summaries, comparison windows and timing curves. | Called before rendering. It does not alter source timestamps. |
| `validate_results.py` | Independently checks exported counts, proportions, means, intervals and cumulative points. | Called automatically after numerical CSV export. |
| `write_tables.py` | Produces four sequentially numbered tables as CSV and standalone HTML. | Called during a full analysis. |
| `plot_style.py` | Applies shared plot settings and writes SVG only. | Supplies fonts, dimensions, colors and stable SVG identifiers. |
| `plot_figures.py` | Implements the six numbered descriptive figures. | Called by the full analysis and independent rendering entry point. |
| `install_dependencies.py` | Installs the declared numerical/plotting dependencies. | Run once in the intended environment; supports an explicit target Python. |

## Quick start on a local computer

Use Python 3.11–3.13; the computation has been checked with Python 3.12.16.
Extract the program ZIP and open a terminal in its `notification_analysis` folder.

```bash
python install_dependencies.py
python run_analysis.py --input "/path/to/events.csv" --output results.zip
```

If `--input` is omitted, the program requests a CSV or ZIP path interactively:

```bash
python run_analysis.py
```

For a data ZIP containing one CSV:

```bash
python run_analysis.py --input data.zip --output results.zip
```

If a data ZIP contains multiple CSV files, explicitly select a member:

```bash
python run_analysis.py --input data.zip --csv-member "exports/events.csv" --output results.zip
```

The program rejects ambiguous choices instead of selecting the first available
CSV. Only the chosen CSV is read; other files in a data ZIP are not executed or
extracted. CSV input can use comma, semicolon or tab delimiters and UTF-8 with
or without a byte-order mark. The maximum expanded CSV size is 256 MiB.

To work in an isolated environment, create and activate a standard Python
virtual environment before installation. In Colab, the separate notebook
automatically creates an isolated analysis environment and passes its Python
executable to the installer. GPU acceleration is not required.

## External data contract

The analysis expects nested recording stages: an access timestamp requires a
detection/activity indicator, and an indicator requires positive delivery
confirmation. Contradictions are reported; rows are not silently removed or
corrected. No specific event count, study length or message frequency is assumed.

| Field | Accepted column names | Meaning |
|---|---|---|
| Group | `Configuration`, `group`, `configuration` | Device/configuration/recording group. |
| Study label | `User_ID`, `user`, `participant_id`, `study_label` | Opaque label for repeated records. |
| Category | `Notification_Type`, `category`, `type` | Category label; arbitrary nonempty text is supported. |
| Reference time | `reference_timestamp`, `dispatch_timestamp`, `Delivered_Timestamp` | Exported reference used for date grouping and interval subtraction. |
| Delivery status | `Delivery_Status`, `delivered`, `delivery_confirmed` | Positive or negative confirmation. |
| Indicator time | `Detected_Timestamp`, `indicator_timestamp`, `detection_timestamp` | Optional recorded activity/detection indicator. |
| Access time | `Responded_Timestamp`, `access_timestamp`, `response_timestamp` | Optional recorded information access. |
| Event ID | `Transaction_ID`, `event_id`, `transaction_id` | Optional unique event identifier. |

Header matching is case-insensitive. Supplying multiple aliases for the same
field is ambiguous and rejected. Accepted positive statuses are OK, DA, YES,
TRUE, 1 and DELIVERED; negative statuses are NE, NO, FALSE, 0 and UNDELIVERED.
Status matching is case-insensitive. Missing event IDs are replaced only by
explicitly documented source-row labels; measurement values are not generated.
An existing event-ID column must be nonempty and unique.

Timestamps must be ISO-compatible date/time strings, with up to six fractional
digits. Empty optional timestamps remain empty. Mixed timezone-aware and naive
timestamps are rejected. Dates and hours are grouped as recorded; the program
does not convert timezones or synchronize device clocks. A label may occur in
more than one group; individual summaries are group-specific and do not imply
independent cohorts.

The physical meaning of a timestamp must be supplied by the data producer.
For example, the name `Delivered_Timestamp` alone does not establish an actual
receipt timestamp. Interval exports are reference-to-recorded-access intervals,
not automatically network latency or validated human reaction times. Detection
indicators are not automatically validated measurements of user awareness.

If information access was not observed for a group, list its exact name in
`analysis.unobserved_access_groups`. R and S are then undefined for that group,
displayed with dashes in the presentation table, and omitted from access-only
figures. Exported counts remain available. A zero count alone is not used to
infer that instrumentation was unavailable. If the access-time column is absent
entirely, all groups are marked as having unobserved access.

## Analysis definitions

- D = delivery confirmations / generated records, expressed as a percentage.
- P = recorded detection/activity indicators / delivery confirmations.
- R = recorded information access / recorded indicators.
- S = recorded information access / generated records.

Zero denominators remain undefined. Individual and pooled summaries are exported
separately. Colored trajectory lines are arithmetic means of individual
proportions, which can differ from ratios of pooled counts.

Observation periods default to seven days, anchored at the first recorded
reference date. The final period can be shorter. Missing observation periods
produce gaps rather than fabricated zeros. First/last comparisons use equal,
non-overlapping windows, defaulting to seven days; shorter datasets receive
shorter windows. A one-day dataset has no first/last comparison.

Timing summaries use records with an access timestamp and linear quantiles at
position `(n - 1) * q`. Decimal arithmetic preserves recorded interval precision.
Presentation tables use two decimals with ROUND_HALF_UP. Full-precision outputs
are retained under `data/`.

Cumulative curves divide recorded-access counts by **all generated records**
for the group/category, including records without access. Their final height is
S. Curves stop at the largest exported interval and do not establish complete
follow-up, response probabilities by a deadline or safety performance.

## Figures and tables

Figure numbering is independent of any publication. All figures use one format:
SVG. Internal panel labels are letters; filenames use stable sequential numbers.

| File | Content |
|---|---|
| `figure_001.svg` | Four mutually exclusive recorded outcomes as stacked percentages. |
| `figure_002.svg` | Individual S percentages and group means. Vertical display offsets reveal overlapping symbols without changing S. |
| `figure_003.svg` | Individual and mean S trajectories by observation period. |
| `figure_004.svg` | Cumulative fractions of recorded information access. |
| `figure_005.svg` | Individual and mean D trajectories. |
| `figure_006.svg` | Individual and mean P trajectories. |
| `table_001.csv` / `.html` | Recorded event counts. |
| `table_002.csv` / `.html` | Operational D, P, R and S percentages. |
| `table_003.csv` / `.html` | First/last window comparison. |
| `table_004.csv` / `.html` | Timing sample size, median, quartiles and 90th percentile. |

Selecting a subset does not renumber its identity: choosing figure 4 produces
`figure_004.svg`. SVG is the only graphical format in the program's outputs.
Standalone HTML tables support convenient offline inspection; CSV tables
support editing and reuse.

## Central visual settings

Defaults are in `settings.py`. User JSON overrides are optional external inputs,
not required files in the program ZIP. A result ZIP records effective settings.

For example, save the following as `my_settings.json`:

```json
{
  "analysis": {
    "period_days": 7,
    "comparison_days": 7,
    "unobserved_access_groups": []
  },
  "plot": {
    "width_mm": 160,
    "font_family": "DejaVu Sans",
    "font_size": 9,
    "title_size": 10,
    "label_size": 9,
    "tick_size": 8,
    "legend_size": 8,
    "individual_linewidth": 0.6,
    "mean_linewidth": 1.6,
    "curve_linewidth": 1.5,
    "hspace": 0.75,
    "wspace": 0.30,
    "figures": {
      "4": {"height_mm": 170, "curve_linewidth": 2.0}
    }
  }
}
```

```bash
python run_analysis.py --input events.csv --config my_settings.json --output results.zip
```

`plot.palette` holds group colors; `plot.outcome_colors` holds four outcome
colors. `group_colors`, `group_labels` and `category_labels` provide mappings
from exact input labels to custom display values. They change presentation,
not data identifiers. Per-figure overrides under `plot.figures` take precedence
over shared plot settings.

Sizes use millimeters, font/line/marker sizes use Matplotlib point units, margins
use figure fractions, and `hspace`/`wspace` are relative subplot spacings.
Per-figure options additionally accept `height_mm`, `left`, `right`, `top`,
`bottom`, `y_min`, `y_max` and a timing `x_max`. Axis limits that would hide
observations are rejected rather than silently clipping data.
`legend_x`, `legend_y` and `legend_columns` control legend placement and layout.
Setting an optional per-figure dimension or limit to JSON `null` restores its
automatic/default behavior.

## Redraw without repeating analysis

```bash
python render_figures.py --input results.zip --config my_settings.json --figures 4 --output results_redrawn.zip
```

The cached files are checked against their recorded hashes first. Numerical
analysis is not recomputed. Selected SVG files are redrawn, existing tables and
CSV files are retained, and a complete new result ZIP is returned. Unselected
figures keep their previously recorded per-figure settings. The manifest
distinguishes the original analysis environment/code from the rendering
environment/code and links the new archive to the previous archive's hash.

Changes to period lengths or access-observation availability require a full
analysis. The renderer rejects changed analysis settings instead of reusing
incompatible summaries. Use `--figures 1,4` or `--figures all` as needed.
Existing output archives are protected unless `--overwrite` is explicitly used.

## Result ZIP structure

| Location | Content |
|---|---|
| `input/input_data.csv` | Unchanged selected CSV bytes, including when input was zipped. |
| `data/` | Event intervals, pooled, participant, daily, period, first/last, timing and reference-hour CSV exports. |
| `tables/` | Four numbered CSV and HTML tables. |
| `figures/` | Numbered SVG figures only. |
| `settings_used.json` | Effective configuration for reproducing the run. |
| `analysis_metadata.json` | Header mapping, dimensions, counts, timing meaning and denominators. |
| `validation_report.json` | Independent arithmetic verification results. |
| `manifest.json` | Versions, input/source hashes, script hashes, per-figure settings and output hashes. |
| `render_validation.json` | Added after a cached rendering operation. |
| `README.md` | Brief description of the result archive. |

The result ZIP is separate from the small program ZIP. The program does not
upload or publish inputs or outputs. Uploads and downloads in Colab are initiated
by the user through the notebook.

## Colab workflow

Use the separately supplied `Notification_Analysis_Colab.ipynb`:

1. Upload the program ZIP, containing scripts and README only.
2. Upload an external CSV or ZIP data file.
3. Install dependencies in the isolated analysis environment.
4. Adjust analysis and visual settings in the parameter cell.
5. Run the full analysis and inspect numbered tables/SVG figures.
6. Optionally adjust settings and redraw selected figures from the cached result.
7. Download the latest result ZIP.

Notebook parameter annotations provide a form in Colab and remain ordinary
editable Python assignments in other notebook viewers. The application forces
the non-interactive Agg backend before importing Matplotlib; an inherited
inline notebook backend is not required in the analysis environment.

## Validation scope

Checks operate on the supplied data rather than fixed participant counts or
precomputed publication values. Independent integer loops verify aggregation
and operational percentages; numerical CSV files are re-read before checking.
Linear quantiles are cross-checked with NumPy, cumulative points are checked
against individual source intervals, and input hashes confirm that source data
have not changed. The archive is checked for ZIP integrity before completion.

The program is descriptive. It does not establish random assignment, independent
groups, representative sampling, validated human perception or causal effects.
It does not generate event timestamps or reconstruct event-generation software.

