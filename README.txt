REPO UPLOAD — synoptic_workshops (GitHub web upload)
Extract so that the site-* folders sit at the top level of the repo, then upload.

site-brd4/day1-pharmacology/data/task3_compound_screen.js
    Column "BD1/BD2 Ratio" renamed to "BD2 Kd / BD1 Kd (fold)" in all 100 rows.
    The old name was the wrong way round: the column holds BD2 Kd divided by BD1 Kd,
    so a large value means BD2 is bound more WEAKLY. Values are unchanged.

site-brd4/day1-pharmacology/index.html
    Screening-table column config updated to the new key, and box 1.3.b reworded
    to refer to "the BD2 Kd / BD1 Kd ratio".

site-brd4/index.html
    Overview prose: "BD1/BD2 selectivity" -> "BD2-versus-BD1 selectivity".

site-BACE1/day2-adme-pk/index.html
    PK doses corrected from 3 mg/kg iv / 30 mg/kg po to 1 mg/kg / 10 mg/kg, in all
    four places. The curves were generated at 1/10: reconstructed clearance matches
    the Day 6 values only at 1 mg/kg. At the old stated dose students' CL and Vd
    came out exactly 3x too high.

site-*/assets/js/report-view.js  (all five sites)
    Blank verdict now renders as "Continue (default - dropdown not changed)" instead
    of "- not answered -". The screening table sets the dropdown to Continue in code,
    which fires no change event, so an untouched row is never saved; the report then
    misreported it as unanswered. No stored data is altered.
    site-5HT6's report-view.js was additionally REPLACED with the current shared
    version, which it had never received. It now has the Day 5 "Load answer key
    (markers only)" control and the "Reference (correct)" column, so its 60 spectra
    marks can be marked against a key. All five sites now carry an identical file.
    Verified in a headless browser against the real 5-HT6 Day 5 data: 27 spectra
    tables render, the loader appears, loading a key adds the Reference columns,
    "Marks available: 100" is unchanged and there are no console errors. The NMR
    columns adapt correctly to 5-HT6's own row shape (delta / Mult. / J / nH, with
    no empty Integ. column) - buildTable drops columns that hold no data.
