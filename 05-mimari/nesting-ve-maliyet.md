# Nesting ve üretim maliyeti

## Nesting
Input: immutable parts polygons (incl holes where allowed), sheet W/H, gripper/trim/margins, gap, allowed rotations, grain direction, quantity and part ratio, machine constraints. Validate finite positive numbers, usable sheet and material orientation. MVP: bounding-box/grid baseline with exact polygons verification; next NFP/offset based irregular nesting with rotations and optional mirrored only if explicit artwork/grain compatibility; multi-part ratio and sheets. Common-line cutting disabled until tooling proof. Optimize utilization/quantity then cost, deterministic seed, time budget with best feasible candidate; not guarantee global optimum. Manual placements use same validator; reject overlaps and gap, check containment. Export placements same transform list as preview. Candidate stats: usable and gross area, material area, waste, number per sheet, cut/crease total, rotations, sheet count, runtime, solver version, constraints. Grain and print direction cannot be silently violated for yield.

## Maliyet
Price profiles versioned, currency ISO 4217 and decimals (minor units or decimal library). Qty `Q > 0`, pieces/sheet `n > 0`; simple one-part case: good sheets = ceil(Q/n); with yield fraction `0 < y ≤ 1`, planned sheets = ceil(good sheets/y) + setup sheets (explicit separate convention). Multi-part assemblies require complete sets across sheets, not total loose pieces. Material = planned sheets × sheet cost (or area×unit cost with unit conversion). Operations fixed setup + variable rate × explicit metric (sheet, piece, cut length, time, area). Printing, die-cut, glue, laminate, finish, packing, shipping optional; wastage not double-counted. Margin vs markup separate formulas: margin target m: price=cost/(1-m); markup k: price=cost*(1+k); taxes separate. Missing rates → incomplete, never zero default. Rank feasible candidates by total cost, display per-unit, per-sheet, waste, setup, assumptions and price source. Currency conversion optional dated source; no hidden FX.

## Deterministic example (hypothetical)
Q=1000, n=8, yield=0.95, setup sheets=5 → good=125, production=132+5=137. Sheet 2.00, print 0.30/sheet, cut 0.20/sheet, setup 50.00, glue 0.05/good piece → total 274+41.10+27.40+50+50 = 442.50, unit 0.4425. Rounding policy applies at output, not intermediate multiplication. Example excludes tax, profit and other operations; not market estimate.

## Tests
Overlap and touching rules, boundary/gripper, rotations and grain, no-fit, timeout valid partial, holes allowed only policy, multi-part ratio, qty rounding, yield=0 reject, missing costs, currency mismatch, immutable quote. Compare baseline vs optimizer; independent geometry validation before recommending. Cost optimizer must not call cheaper invalid nesting a winner.

## V2 güncellemesi
V2: compare candidates with asymmetric margins; record candidate layout ID, solver version, X/Y (manual pair required together), utilization/constraint diagnostics; costs use approved placement hash.
