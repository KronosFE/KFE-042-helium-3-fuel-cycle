# KFE-042: The D-3He Fuel Cycle Does Not Close Indigenously: Helium-3 Supply, the Lunar Gate on Burner-Scale Fuel, and the Breeder's Strategic Co-Product

- **Paper:** [10.5281/zenodo.24546848](https://doi.org/10.5281/zenodo.24546848)
- **Author:** P. I. Ford, Kronos Fusion Energy ([ORCID 0000-0003-0395-1752](https://orcid.org/0000-0003-0395-1752))
- **Published:** 3 December 2026
- **Collection:** Kronos Fusion Energy, Dec 2026 Edition ([10.5281/zenodo.24852053](https://doi.org/10.5281/zenodo.24852053))
- **Code:** [kronos-ml](https://github.com/KronosFE/kronos-ml), the KODEX code family
- **Licenses:** code Apache-2.0; data, figures and text CC-BY-4.0

## Abstract

> The appeal of a deuterium-helium-3 (D-3He) burner is its low neutron yield; its obstacle is the fuel, because helium-3 is essentially absent from the terrestrial inventory. A recurring proposal is to close the loop indigenously by breeding surplus tritium in a companion machine and letting it decay to helium-3. This record tests that closure with a first-principles mass balance and reports the honest negative: the loop does not close at any realistic tritium-breeding ratio. The burner net makeup demand is 170.2 kg of helium-3 per full-power year for the reference 4.30 GW-fusion burner after crediting an in-machine D-D reseed of 18.1 percent; the gross consumption rate (1.315e21 per second) reproduces the frozen anchor. Solving the decay-reservoir kinetics for the breeder, banking a unit's surplus tritium and harvesting its beta-minus decay yields an equilibrium helium-3 rate equal to the surplus-tritium rate, 0.89 / 1.62 / 3.82 kg/yr per unit across TBR 1.186 / 1.34 / 1.80. Two properties of the 12.32-year half-life make this route unfit as bulk fuel: reaching 90 percent of equilibrium takes 40.9 yr, and equilibrium requires a standing tritium bank of 15.8 to 67.9 kg per unit. The resulting closure ratio is 192 / 105 / 45 breeders per burner. Burner-scale helium-3 is therefore lunar-gated (a program assumption of approximately 2038 to 2040, drawn from the lunar-resource literature, not a result of this balance); the breeder's helium-3 is a strategic co-product of real value at the ~0.15 kg/yr-per-unit in-vessel scale, not a bulk fuel supply. Strategic value is not revenue, and decay-sourced supply is not fleet fuel; both distinctions are kept sharp, and neither machine is presented as net-power. Public baseline only: no financial, supply-chain, or intellectual-property content. Breeder design point I_p 9.66 MA, B_0 8.0 T, centrepost 16.84 T, Q 3.076, P_fus 85.04 MW; reference burner Q_E 1.318, neutron fraction 5.44 percent, plug field 26.49 T. Two caveats are carried openly: the lunar-supply timeline is an external program assumption, and the lunar-scale sizing is a schematic estimate from cited regolith grades, not a Kronos result; neither affects the sign or the order of magnitude of the closure ratio.

## What is in this repository

| Path | Contents |
|---|---|
| [`the-d-3he-fuel-cycle-does-not-close-indigenously-helium-3-supply.pdf`](the-d-3he-fuel-cycle-does-not-close-indigenously-helium-3-supply.pdf) | The paper, print-clean PDF |
| [`the-d-3he-fuel-cycle-does-not-close-indigenously-helium-3-supply.html`](the-d-3he-fuel-cycle-does-not-close-indigenously-helium-3-supply.html) | The paper as a self-contained web page ([read it online](https://kronosfe.github.io/Publications/KFE-042%20%E2%80%94%20helium-3-fuel-cycle/the-d-3he-fuel-cycle-does-not-close-indigenously-helium-3-supply.html)) |
| [`KFE-042_package/`](KFE-042_package) | The data and code package: `data/`, `inputs/`, `scripts/`, `figures/`, a README, reproduction notes, provenance, data dictionary and SHA-256 checksums |
| `KFE-042_share.png` | Share image |
| `CITATION.cff` | Citation metadata (GitHub: Cite this repository) |
| `LICENSE` | Apache License 2.0 for the code; data, figures and text are CC-BY-4.0 ([`KFE-042_LICENSE-DATA`](KFE-042_package/KFE-042_LICENSE-DATA)) |

## Reproduce

```bash
cd KFE-042_package
sh KFE-042_verify.sh       # check every file against its SHA-256 checksum
sh KFE-042_reproduce.sh    # regenerate the figures from data/ and re-run the public-canon check
```

Environment, dependencies and expected outputs: [`KFE-042_REPRODUCE.md`](KFE-042_package/KFE-042_REPRODUCE.md).
Provenance and validation: [`KFE-042_PROVENANCE.md`](KFE-042_package/KFE-042_PROVENANCE.md).
Field definitions: [`KFE-042_DATA_DICTIONARY.md`](KFE-042_package/KFE-042_DATA_DICTIONARY.md).

## Cite

Ford, P. I. (2026). *The D-3He Fuel Cycle Does Not Close Indigenously: Helium-3 Supply, the Lunar Gate on Burner-Scale Fuel, and the Breeder's Strategic Co-Product*. Kronos Fusion Energy, Dec 2026 Edition. https://doi.org/10.5281/zenodo.24546848

## More from the edition

The other papers are in [KronosFE/Publications](https://github.com/KronosFE/Publications) and at
[kronosfusionenergy.com/publications](https://www.kronosfusionenergy.com/publications).
Kronos Fusion Energy is a family-owned American company; public enquiries go through
[kronosfusionenergy.com/contact](https://www.kronosfusionenergy.com/contact).
