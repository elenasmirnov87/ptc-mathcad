<h1 align="center">PTC Mathcad - Engineering Calculation Software on Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-3178c6?style=flat&labelColor=24292e" alt="Version 2026"></p>

<p align="center"><i>PTC Mathcad - engineering calculation software, live math notation, unit-aware solving, API scripting</i></p>

<p align="center"><img src="./assets/cover.png" alt="PTC Mathcad on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Deploy on Windows 10/11</h2>

<p align="center">
  <a href="https://elenasmirnov87.github.io/ptc-mathcad/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About PTC Mathcad

PTC Mathcad is engineering calculation software from PTC for the Windows desktop. It combines live math notation, unit-aware solving, and API scripting so engineering and design teams can document, verify, and reuse calculation worksheets.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 8 GB | 16 GB or more |
| GPU | DirectX 11 capable | Dedicated GPU, 2 GB VRAM |
| Storage | 10 GB free | 20 GB free SSD |
| Product | Mathcad Prime 9.0 | Mathcad Prime 10.0 |

## Recipes

### Recipe 1: Solve a system of equations symbolically

Use the symbolic solver to get exact expressions instead of numeric approximations.

1. Open a new worksheet and type the equations on separate lines.
2. Type `solve` followed by a comma and the variable list, then press Enter.
3. Right-click the result and choose **Evaluate Symbolically** from the context menu.
4. Assign the output to a named variable with `:=` to reuse it downstream.

**Gotcha:** Symbolic results can expand to unwieldy length, so apply **Simplify** from the context menu before using them in later steps.

### Recipe 2: Define a unit-aware function and plot it

Build a function that carries units so downstream calculations stay consistent.

1. Type `f(x) := 3*x^2 + 2*x` and assign units to `x` as `x := 1 m`.
2. Insert a **2D Plot** from the Insert ribbon and place it on the sheet.
3. Set the x-axis range with a range variable such as `x := 0 m, 0.1 m .. 5 m`.
4. Enter `f(x)` in the plot placeholder and press Enter to render the curve.

**Gotcha:** Mixing unit systems inside one expression throws a unit mismatch error, so keep every term in the same base unit before plotting.

### Recipe 3: Insert a solve block for a constrained problem

Use a solve block to find values that satisfy constraints and an objective.

1. Type `Given` on its own line to open the solve block.
2. Enter the constraint equations and an initial guess above `Given`.
3. Type `Find(x, y)` and press `=` to compute the solution.
4. Wrap the block in `Minimize` or `Maximize` to optimize instead of just solve.

**Gotcha:** Solve blocks need a reasonable initial guess, and a guess far from the real root can fail to converge, so seed guesses from a rough plot.

### Recipe 4: Connect a worksheet to an external data source

Pull measured values from a CSV or Excel file into the calculation.
​
1. Go to **Input/Output** on the ribbon and choose **READCSV** or **READEXCEL**.
2. Browse to the file, set the delimiter or sheet name, and click **OK**.
3. Assign the returned matrix to a variable, for example `data := READCSV("path.csv")`.
4. Reference individual columns with `data^<1>` and `data^<2>` in later formulas.

**Gotcha:** If the source file moves, the worksheet keeps a stale path, so store data files in the same folder as the worksheet or use a full path.

### Recipe 5: Script a repetitive calculation with the API

Automate a worksheet that runs the same math across many parameter sets.
​
1. Enable the API by installing the Mathcad Prime API component during setup.
2. Open your worksheet in the API host and reference the worksheet object in your script.
3. Set input values through the worksheet interface, then call the calculation region.
4. Read the output variables back into your script and write results to a report file.

**Gotcha:** The API only sees defined worksheet regions, so mark inputs and outputs with explicit names and avoid hidden collapsed areas.

### Recipe 6: Export a finished worksheet to PDF

Share a locked, printable version of the calculation for review.

1. Go to **File > Export > PDF** and choose the destination folder.
2. Select the page range and set the quality option in the export dialog.
3. Confirm that plots and units render correctly in the preview.
4. Click **Export** and open the PDF to verify formulas and results survived conversion.

**Gotcha:** Collapsed regions are excluded from PDF output, so expand any hidden derivation sections you need reviewers to see.
​
## FAQ

### Can I open legacy Mathcad .mcd files in Mathcad Prime?

Yes, Mathcad Prime converts older .mcd worksheets on open, but complex legacy formatting may shift and the conversion should be checked before reuse.

### Does Mathcad Prime support unit systems other than SI?

Yes, it ships with SI, US customary, and CGS unit systems, and you can define custom units in the unit definition area of a worksheet.

### How does Mathcad handle simultaneous equation solving?

You place the equations inside a solve block between `Given` and `Find`, supply initial guesses, and the numeric engine iterates to a solution.

### Can Mathcad worksheets be locked against editing?

Yes, you can protect a worksheet with password-based protection for editing and for content, set from the Protect Worksheet option under the File menu.

## Notes

PTC and Mathcad are trademarks or registered trademarks of PTC Inc. or its subsidiaries. Windows is a trademark of Microsoft Corporation. Worksheet features, API availability, and export options can change between Mathcad Prime releases, so confirm behavior against the documentation for your installed version.

<!-- m:f68bd30fc5 -->

