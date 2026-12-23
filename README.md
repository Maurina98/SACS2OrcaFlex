SACS TO ORCAFLEX CONVERTER
============================
A Python-based tool for the automated conversion of SACS structural models into OrcaFlex line models. Structural members, plates and applied loads are mapped to equivalent line and 6D buoy elements, with consistent weight, centre of gravity and member offsets, to support offshore installation and hydrodynamic analysis.
What this does


---------------
Converts a SACS structural model (sacinp file) into an OrcaFlex model
that can be opened directly:

    SACS input file          OrcaFlex model          Report
    ---------------          --------------          ------
    sacinp.Jacket            Jacket.yml              Jacket_report.txt
    sacinp.Bridge            Bridge.yml              Bridge_report.txt

The output takes its name from the part after "sacinp.".

    SACS                     OrcaFlex
    ----                     --------
    MEMBER                   Line, both ends connected to the COG buoy
    GRUP / SECT              Line type (one per GRUP card in use)
    PLATE                    6D buoy with the same weight and shape
    LOAD (vertical)          6D buoy with weight = load / 9.80665
    (none)                   "COG" 6D buoy, a tiny reference body that
                             holds everything together

Weight, centre of gravity and member lengths follow the SACS model,
including MEMBER OFFSETS. Members are never dropped because of their
section: if a section cannot be read, a stand-in tube is used and the
report says so.


Requirements
-------------
- Python 3.8 or newer
- PyYAML

Install PyYAML once:

    python -m pip install pyyaml

In Thonny: Tools > Manage packages, search for "pyyaml", then Install.


Folder setup
-------------
Put the script in the same folder as your SACS file(s):

    my_model_folder/
        SACS_to_OrcaFlex.py
        sacinp.Jacket

Output files are written into that same folder. If there are several SACS
files in the folder, all of them are converted.


Running it interactively (Thonny, or double-click "Run")
-----------------------------------------------------------
1. Open the script in Thonny (or any Python IDE) and press Run - no
   command-line arguments needed.
2. Choose how I-beams are modelled:
       1) Equivalent cylinder    same area and weight, OD/ID pipe
       2) General line type      exact EA, EIx, EIy and GJ
   Use 2 if the I-beams carry significant bending.
3. Choose where the COG buoy is placed:
       1) SACS model origin (0, 0, 0)
       2) Centre of gravity of the model
       3) Your own X, Y, Z in metres
   This only moves the reference point. The structure stays where it is.
4. Choose what to do with the SACS applied loads:
       1) All applied loads      joint loads and member loads
       2) Joint loads only
       3) None                   structure only
5. The script converts the file(s) and prints a summary, e.g.:

         SACS Model      OrcaFlex Model   Status      Notes
         -------------   --------------   -------   -------
         sacinp.Jacket   Jacket.yml       OK              1

6. Press Enter to close.
7. Open the .yml file in OrcaFlex.


Checking the weight against SACS
-----------------------------------
Do this for every model before using it.

1. Open the report. Page 1 shows "Weight And Center Of Gravity".
2. Compare the "Self weight" row, in kN, with the SACS self weight load
   case (DEAD, no buoyancy, factor 1.0).
3. Compare the "Applied loads" row with the SACS sum of the applied load
   cases, factor 1.0.
4. Compare X, Y, Z in the same way. "Self weight" and "Total" have
   different centres of gravity, so compare like with like.

Compare in kN rather than tonnes. SACS tonnes may use 9.81 while the
script uses 9.80665, which gives a difference of about 0.03%.


Reading the report
---------------------
The last page is an index. A section is left out if the model has nothing
to show in it.

    Weight And Center Of Gravity    weight and COG per type of element
    Model Summary                   element counts, extents, COG buoy
    I-Beam Sections                 I-beams and their equivalent cylinder
    Plate Elements                  weight per plate group
    Applied Loads / Load Cases      what was converted, and why
    Warnings                        cards that need your attention
    Placeholder Sections            sections that could not be read
    Member Offsets                  joint-to-joint and line length
    Plate Buoys                     every plate buoy
    Applied Load Buoys              every load buoy


Model browser in OrcaFlex
----------------------------
Objects are sorted into folders:

    COG
    Beam members       one folder per SACS group
    Plates
    Applied loads      one folder per load name (PAINT, ANODE, ...)


Running it from the command line
-----------------------------------
    python SACS_to_OrcaFlex.py sacinp.Jacket

Without a file name but with at least one option, every SACS file next to
the script or in the current folder is converted. With no arguments at
all, the interactive menu starts.

Optional arguments:

    -o, --output PATH         Output .yml (one input file only)
    --section-mode MODE       pipe (default) or general
    --cog-position WHERE      origin (default), gravity, or X,Y,Z
    --cog-mass TE             COG buoy mass in te (default 0.001)
    --applied-loads WHICH     all (default), joint or none
    --load-cases LIST         Load cases to convert, e.g. 2JK,11A
                              (default: every case with a net weight)
    --offsets MODE            apply (default) or ignore
    --segments MODE           apply (default) or first
    --plates MODE             buoy (default) or skip
    --plate-cd CD             Plate drag coefficient (default 1.2)
    --density SOURCE          sacs (default) or fixed
    --fixed-density T_M3      Density used with --density fixed
    --E SOURCE                sacs (default) or template
    --eq-inertia MODE         geo (default), strong or weak
    --names STYLE             sacs (default, e.g. 101-102) or seq
    --roll                    Write the SACS roll angle to the lines
    --units SYSTEM            auto (default), metric or english
    --template PATH           Take general data from your own .yml
    --version                 Print the script version and exit

Example with exact I-beam stiffness and the COG buoy at the centre of
gravity:

    python SACS_to_OrcaFlex.py sacinp.Jacket --section-mode general --cog-position gravity

Exit code is 0 if every conversion succeeded, 1 otherwise.


Sections that cannot be read
-------------------------------
Tubes, cones and wide-flange (WF) sections are read from the SACS file.
Standard IPE, HEA and HEB names are built in.

Any other section (box, angle, channel, plate girder, ...) uses a stand-in
20 cm tube with the WRONG weight and stiffness, and is listed under
"Placeholder Sections" in the report. To correct it, create a file named
section_overrides.csv next to the script or the SACS file:

    section,area_cm2,iy_cm4,iz_cm4,j_cm4
    BOX300,140.0,19500,19500,29300

Use the section name exactly as in the SACS file, then run the script
again.


Assumptions worth knowing about
-----------------------------------
- Load combination factors (LCOMB) are not applied. Weights are the
  unfactored self weight and loads.
- A load case whose loads cancel out (for example a couple used to shift
  the COG) is not weight, so it is not converted.
- Only vertical loads in global axes are converted. The report lists the
  others.
- Uniform member loads act between the offset ends of the member.
- Several GRUP cards with the same name are one segmented member. They
  become one line type each (LG2, LG2-2, LG2-3), in order from the first
  joint to the second.
- A cone becomes a uniform tube with the mean diameter and the cone's
  wall thickness.
- MEMBER1 offsets are read as global axes and MEMBER2 as local axes.
- Plate offsets and plate stiffeners are not included.
- Built-in IPE, HEA and HEB properties should be checked against your
  section tables.
- English-unit files are converted to metric, but this has not been
  checked against a real English model.
- Members are placed as in SACS. Restraints, releases and SACS code-check
  data are not converted.


Editing a converted model
----------------------------
Running the script again replaces the .yml file it wrote before. If you
have edited a model in OrcaFlex, save it under a different name.

As a safety net, an existing .yml that was not written by the script is
first copied to <name>_backup_<date>_<time>.yml.


Troubleshooting
------------------
"No module named 'yaml'"
    - PyYAML is not installed. See "Requirements" above.

"No SACS input file found"
    - Check that the SACS file is in the same folder as the script and is
      named sacinp.<name>.

"Not converted"
    - The reason is printed under the table. "No usable MEMBER found"
      means the file is not a complete SACS model.

Self weight does not match SACS
    - Look for "Placeholder Sections" and "Warnings" in the report.
    - Check that SACS shows the unfactored self weight only, not a load
      combination.

Total weight is higher than the SACS self weight
    - The total includes the applied loads. Compare the "Self weight" row,
      or choose "None" for applied loads.


Checking the script itself
-----------------------------
    python tests/self_test.py

This checks the calculations against known values. It is not needed for
normal use.
