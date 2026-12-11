# TMP in Motion — Interactive Pressure Teaching Tool for Hemodialysis

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Platform](https://img.shields.io/badge/Platform-Web%20Browser-green)
![Language](https://img.shields.io/badge/Language-English%20%2F%20Japanese-orange)

<table>
<tr>
<td valign="top" width="480">

日本語版: [README.ja.md](README.ja.md)

An interactive, browser-based teaching tool for building a feel for **transmembrane pressure (TMP)** during hemodialysis. Move sliders for blood flow (QB), downstream resistance/VA stenosis, dialyzer fouling/clotting, ultrafiltration rate, and online HDF substitution rate, and watch dialyzer inlet pressure (PBi), venous pressure (PBo), dialysate pressure (PF), the blood-side pressure drop (ΔP), and TMP respond in real time on a circuit schematic.

Unlike the other two apps in this series, this is not a procedure simulator — it is a **conceptual physics tool**: there is nothing to "complete" or get right/wrong. The goal is to build intuition for *why* TMP moves the way it does, including a case the literature highlights: under pre-dilution online HDF, raising blood flow can push TMP in opposite directions depending on which formula you're reading (up for formulas that include PBi, down for the PBi-free simple formula) — under plain HD, both formulas move the same direction.

TMP is shown using the **"simple" formula** (venous pressure − dialysate pressure, close to what many consoles display/alarm on), with the **academic formula** value ((PBi+PBo)/2 − dialysate pressure, from JSDT's dialyzer performance evaluation method) shown alongside, so you can see concretely how the formula changes what TMP looks like for the same physical state.

**Live demo:** https://kariagepompadour.github.io/hemodialysis-tmp-simulator/

**Recommended:** works on PC, tablet, and phone — it's just sliders, no precise clicking required. On phones, the circuit diagram and pressure readouts stay pinned at the top while you scroll through the sliders below.

**Bug reports & feedback:** use the "📮 Feedback" button in the app, or [this form](https://docs.google.com/forms/d/e/1FAIpQLSeFubPbCMs8x3hFxMKXE5KsN56Ke3uGzG4L-SAMbI5nE-nPog/viewform) (we cannot promise individual replies)

</td>
<td valign="top" width="320">

<img src="poster_en.png" width="320" alt="TMP in Motion poster (EN)">

</td>
</tr>
</table>

> **⚠️ Medical Disclaimer**
> This software is an educational teaching tool only and is not intended for clinical diagnosis, patient treatment, or as a substitute for official medical device instructions or manufacturer manuals. Baseline pressures and each slider's effect size are **illustrative, provisional values** chosen only to reproduce the *direction* of change (up/down/unchanged) documented in the references below — they are not measurements from any real console, and real alarm thresholds and absolute pressures vary by manufacturer and unit.

---

## Key Features

1. **Three Tabs**
   - 🎛 Simulator: just the circuit, the live pressure readouts, and the sliders, with a "Whole circuit / Inside the membrane" view switch.
   - 🧪 Scenarios: the Step 1–3 scenarios plus "Problems 1–4", where you guess the cause from how the numbers change. Pressing a button switches to the simulator with those conditions set.
   - 💡 Tips & notes: terms, formula comparison, membrane types, and tips. Hints on the simulator screen open the relevant tip as a pop-up.
2. **Five Sliders, One Live Circuit**
   - Blood flow (QB), downstream resistance / VA stenosis, membrane fouling/clotting, ultrafiltration rate, and online HDF (pre-dilution) substitution rate — each slider updates the schematic and all five pressure readouts (PBi, PBo, PF, ΔP, TMP) instantly. Raising the substitution rate relabels the membrane in the diagram from "dialyzer" to "hemodiafilter".
3. **Six Built-In Scenarios, Organized in Three Steps**
   - Step 1 (basic principles): raising UF rate. Step 2 (bedside alarm troubleshooting): needle tip occlusion / a circuit kink downstream of the venous chamber (PBi and venous pressure rise together, TMP essentially unchanged either formula — a pattern worth recognizing on its own), contrasted with dialyzer fouling/clotting (the classic "unexplained TMP rise" alarm pattern). Step 3 (applied): raising online HDF substitution rate, then raising blood flow under plain HD vs. under pre-dilution online HDF — the HDF+QB scenario is a two-stage comparison (a 100 mL/min baseline first, then a "Next" button raises it to 250 mL/min) that reproduces the literature's documented case where, under pre-dilution HDF specifically, formulas that include PBi move opposite to the PBi-free simple formula.
4. **Simple and Academic TMP Side by Side**
   - TMP is shown with the simple clinical formula (venous − dialysate pressure), with JSDT's academic evaluation formula ((PBi+PBo)/2 − dialysate pressure) alongside. Scenarios whose explanations are written around academic-formula numbers show the academic formula while they are active. The Tips & notes tab lines up the 2-point, 3-point and 4-point values for the same state.
5. **Bilingual Interface (`EN / JP`)**
   - Instant language switching; all scenario explanations and tips are maintained in both languages.

---

## 💡 Tips (also shown in-app)

- TMP is clinically used for four main things: (1) catching dialyzer clotting early from a gradual rise; (2) safety monitoring for excessive TMP or a filtration abnormality (distinct from blood-leak detection); (3) as one input, alongside residual blood and clotting observed in the circuit, for adjusting anticoagulant dosing; (4) triaging an alarm — a downstream problem (needle, circuit, vascular access) vs. true membrane fouling. This app splits ΔP (the blood-side gap alone) from TMP specifically so you can practice that fourth skill.
- "TMP's absolute value doesn't matter" is an overstatement — real devices do alarm on the absolute number, and it's a useful reference as long as you're reading the same device and formula. What's genuinely not meaningful is comparing numbers across different formulas or different clinics/devices.
- The formula-dependent gap isn't unique to blood-flow changes — the UF rate, substitution rate, treatment mode, or a dialyzer swap can shift things too (documented in a 2016 JSDT journal report, vol. 49 no. 2). Note that "academic formula" is this app's own shorthand, not the one official formula for every device.
- This app's dialysate pressure (PF) is back-calculated from a preset academic-formula TMP target, so it's a qualitative model illustrating direction, not a physical simulator built up from first principles. The academic TMP doesn't reach zero even at zero UF rate because forces like plasma colloid osmotic pressure aren't modeled. Real alarm thresholds and absolute values vary by device and facility — check your own console's manual.

## Related Educational Tools
- **Circuit Setup & Priming Simulator:** [hemodialysis-setup-simulator](https://github.com/kariagepompadour/hemodialysis-setup-simulator) ([live demo](https://kariagepompadour.github.io/hemodialysis-setup-simulator/))
- **Blood Return & Termination Simulator:** [hemodialysis-blood-return-simulator](https://github.com/kariagepompadour/hemodialysis-blood-return-simulator) ([live demo](https://kariagepompadour.github.io/hemodialysis-blood-return-simulator/))
- **A sibling "in Motion" teaching tool, same style:** [ECG in Motion (動かしてわかる心電図)](https://github.com/kariagepompadour/ecg-vector-projection)

## References
- Japanese Society for Dialysis Therapy, *Dialyzer Performance Evaluation Method 2012*
- Nihon Toseki Igakkai Zasshi (Journal of the Japanese Society for Dialysis Therapy) 49(2):187–190, 2016
- *Touseki Care* 2026 Winter Special Issue, Ch.2-5 "Dialysis Monitor"

---

## License & Author
- **License:** MIT License — Copyright (c) 2026 Kariage POMPADOUR Entertainment Corporation
- **Author:** KARIAGEPOMPADOUR
