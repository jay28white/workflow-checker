# Workflow checker

Private review workflow for pipeline design reviews. Each workflow step has a sign-off that a reviewer completes before the next step opens.

## Status

Set-up in progress. Basis of Design: not yet loaded. Documents reviewed will be listed per step.

## Contents

- `review/`: the reviewer login page (encrypted) and the vendor catalogues linked to each step. Catalogue files are in `review/catalogues`.
- `markup/`: the PID-001 Rev A markup page with comment pins, the register and the notepad. Open `markup/index.html` in a browser, with `markup/pid_drawing.png` in the same folder.
- `workflow/`: the pipeline design review workflow diagram as an SVG file.
- `design-checks/`: the nine design checks (`Design_checks.csv`) and the inputs list (`Inputs.csv`). These are exports of the Pipeline design review checklist sheet, revision 4.

## Workflow

Inputs are checked first: fluid type, flow type, pipe material, connection type, and valves and pumps. The P&ID must then be aligned. Nine design checks follow: headloss, pipe sizing, equipment sizing, material derating, buoyancy, differential settlement, pump selection, HDD pull forces, and zone of influence. The result is a pass or a fail. A fail returns the design to the inputs.

Clause references in the sheet and the workflow are plain text. They are not hyperlinks.
