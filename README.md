# Neonatal Eucapnic pH Calculator

An offline, single-file web calculator that corrects umbilical artery pH for the
respiratory (CO₂) component to reveal the underlying **metabolic acidosis** — a
marker used in screening newborns at risk of hypoxic-ischemic encephalopathy (HIE).

## Live app
👉 **https://nncceducation-cpu.github.io/CO2-adjusted-PH/**

## What it does
Three tabs, all calculating live and fully offline (no data leaves the device):

1. **Eucapnic pH** — enter umbilical artery pH & pCO₂ → neonatal eucapnic pH, base
   deficit, and intermediate HCO₃ values, with automatic flags against protocol
   thresholds (pH < 7.0, base deficit ≥ 12 mmol/L).
2. **pH corrected to target pCO₂** — correct a cord gas to any chosen pCO₂.
3. **Henderson–Hasselbalch** — helper, both directions.

## Usage
Open `index.html` in any browser, or use the live link above. No install, no internet required.

## Reference
Daboval T, Ouellet P, Racinet C. *Umbilical artery carbon dioxide decreases the risk
for hypoxic-ischemic encephalopathy.* Acta Paediatrica (2020) 109:2554–2561.

## Disclaimer
Clinical decision support only. Does not replace clinical judgment or institutional
protocols. Verify inputs and interpret in full clinical context.
