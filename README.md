# MIRAP models

Trained [MIRAP](https://github.com/mushroomfire/mirap) machine-learning interatomic potentials: universal models
for 89 elements, models for organic molecules and for 16 metals. Each model comes in up to five tiers, from fast
to accurate: **S**, **M**, **L**, **XL** and **X**.

The models are assets of the release [v1.0](https://github.com/mushroomfire/MIRAP_models/releases/tag/v1.0). The release [v1.1](https://github.com/mushroomfire/MIRAP_models/releases/tag/v1.1) adds files of the same
models for [MDAPY](https://github.com/mushroomfire/mdapy) ([below](#files-for-mdapy)).

## Models

| models | tiers | elements | training data | use |
|---|---|---|---|---|
| `mirap-<tier>-omat.pt` | S, M, L, XL, X | 89 | OMat24 [1] | PBE/PBE+U energies, forces and stress of inorganic materials, with OMat24's DFT settings |
| `mirap-<tier>-oam.pt` | S, M, L, XL, X | 89 | OMAT models fine-tuned on MPtrj [2], sAlex [1, 3] and part of OMat24 | energies compatible with the Materials Project: phase stability, convex hulls |
| `mirap-<tier>-mptrj.pt` | S, M, L, XL, X | 89 | MPtrj [2] only | as OAM, trained on MPtrj alone (compliant with Matbench Discovery) |
| `mirap-<tier>-matpes-pbe.pt` | S, M, L, XL, X | 89 | MatPES 2025.1, PBE [4] | PBE energies, forces and stress |
| `mirap-<tier>-matpes-r2scan.pt` | S, M, L, XL, X | 89 | MatPES 2025.1, r2SCAN [4] | r2SCAN energies, forces and stress |
| `mirap-<tier>-spice.pt` | S, M, L, XL, X | 10 | the MACE-OFF23 training set [5, 6] | organic molecules, ωB97M-D3(BJ)/def2-TZVPPD |
| `mirap-<tier>-spice2.pt` | M, XL | 10 | as SPICE, plus the neutral molecules of the SPICE 2 subsets of MACE-OFF24 [6] | as SPICE, with water and solvated molecules |
| `mirap-<tier>-unep16.pt` | S, M | 16 | the UNEP-v1 dataset [7] | 16 metals and their alloys |

- The 89-element models cover H to Bi and Ac to Pu; the SPICE models H, C, N, O, F, P, S, Cl, Br and I; the
  UNEP16 models Ag, Al, Au, Cr, Cu, Mg, Mo, Ni, Pb, Pd, Pt, Ta, Ti, V, W and Zr.
- S, M, L and XL run in LAMMPS with `pair_style mirap/kk`, X with `pair_style mliap unified`.
- Every S, M, L and XL model also comes as the model file of `pair_style mirap/kk`,
  `mirap-<tier>-<data>.txt.xz` (xz-compressed text; `xz -d` unpacks it), so that LAMMPS runs need no
  Python. Each was checked against its `.pt` file in float64 on two random cells: per atom, the energies
  agree to 1e-8 eV or 1e-9 of their size if larger (the text keeps 10 digits), the forces to 1e-6 eV/Å and the virials to 1e-7 eV.
- Each file carries a model card: `torch.load(file, weights_only=False)["meta"]["info"]`.

## Download

```bash
gh release download v1.0 -R mushroomfire/MIRAP_models -p mirap-m-omat.pt -p mirap-m-omat.txt.xz
sha256sum -c SHA256SUMS --ignore-missing
xz -d mirap-m-omat.txt.xz
```

or from the [release page](https://github.com/mushroomfire/MIRAP_models/releases/tag/v1.0).

## Use

Install PyTorch, then mirap:

```bash
pip install "pymirap[ase]"
```

In Python (ASE):

```python
from mirap.calculator import MIRAPCalculator
atoms.calc = MIRAPCalculator("mirap-m-omat.pt", device="cuda")
```

In LAMMPS (see the [mirap documentation](https://github.com/mushroomfire/mirap) for building LAMMPS with the pair
style), S, M, L and XL read the unpacked `.txt` of the release; X needs its file written by mirap:

```bash
python -m mirap.lammps_mliap mirap-x-omat.pt mirap-x-omat-mliap.pt  # X
```

```lammps
pair_style mirap/kk
pair_coeff * * mirap-m-omat.txt Fe O
```

## Files for MDAPY

[MDAPY](https://github.com/mushroomfire/mdapy) runs the models in Python without PyTorch. S, M, L and XL are read from the
`.txt.xz` files of v1.0. The files of v1.1 are for MDAPY 2.4.0rc1 and newer; they hold the models of v1.0, converted with
mirap 1.2.0:

- **`mirap-x-<data>.txt.xz`**: the X models as model files, for `MIRAP("mirap-x-omat.txt.xz", device="cuda")` on an NVIDIA GPU.
  Not for LAMMPS. Each was checked against its `.pt` file as those above.
- **`mirap-<tier>-<data>.npz`**: the parameters of S, M, L and XL models, to fine-tune them with
  `mdapy.mlip.train_mirap(folder, frames, start="mirap-m-omat.npz")`. The parameters are those of the `.pt` file, bit for bit. There
  are none of X and of the models trained on MPtrj and on SPICE: fine-tune these with `mirap train`.

```bash
gh release download v1.1 -R mushroomfire/MIRAP_models -p mirap-x-omat.txt.xz -p mirap-m-omat.npz
```

| file | size | sha256 (first 16) |
|---|---|---|
| `mirap-x-omat.txt.xz` | 48.7 MB (295.7 MB unpacked) | `69281d5e0a2a1d04` |
| `mirap-x-oam.txt.xz` | 48.7 MB (295.7 MB unpacked) | `df93302b5a09e153` |
| `mirap-x-mptrj.txt.xz` | 50.0 MB (297.3 MB unpacked) | `edd70a613a681ae9` |
| `mirap-x-matpes-pbe.txt.xz` | 49.8 MB (296.7 MB unpacked) | `7c0c8077dbd453cc` |
| `mirap-x-matpes-r2scan.txt.xz` | 49.8 MB (296.7 MB unpacked) | `dc6aa7ca9ff1947d` |
| `mirap-x-spice.txt.xz` | 46.0 MB (153.9 MB unpacked) | `4202138819d6e176` |
| `mirap-s-omat.npz` | 1.3 MB | `55f777eb51661191` |
| `mirap-m-omat.npz` | 5.9 MB | `ee51f916049ced11` |
| `mirap-l-omat.npz` | 20.2 MB | `5ed2df09ad93fee5` |
| `mirap-xl-omat.npz` | 32.0 MB | `069ba400530f29e4` |
| `mirap-s-oam.npz` | 1.3 MB | `5541e68804a3fa8e` |
| `mirap-m-oam.npz` | 5.9 MB | `6fdf915d42bd076c` |
| `mirap-l-oam.npz` | 20.2 MB | `278e3f111a29e597` |
| `mirap-xl-oam.npz` | 32.0 MB | `b959cd51695ce298` |
| `mirap-s-matpes-pbe.npz` | 1.3 MB | `6642c540024d283c` |
| `mirap-m-matpes-pbe.npz` | 5.9 MB | `007c01cb49abe855` |
| `mirap-l-matpes-pbe.npz` | 20.2 MB | `87a950deb5436ce1` |
| `mirap-xl-matpes-pbe.npz` | 33.8 MB | `3ab28691bbb64fce` |
| `mirap-s-matpes-r2scan.npz` | 1.3 MB | `35a4586d75d90c42` |
| `mirap-m-matpes-r2scan.npz` | 5.9 MB | `a956068fc582c861` |
| `mirap-l-matpes-r2scan.npz` | 20.2 MB | `95e40334668f5e68` |
| `mirap-xl-matpes-r2scan.npz` | 33.8 MB | `b5825646d12e01cf` |
| `mirap-s-unep16.npz` | 0.2 MB | `5d3ae9800f7d7817` |
| `mirap-m-unep16.npz` | 0.8 MB | `6ffb253a67897b02` |

## Files

| file | size | sha256 (first 16) | model file for LAMMPS | size | sha256 (first 16) |
|---|---|---|---|---|---|
| `mirap-s-omat.pt` | 1.3 MB | `7b137c8bbd95e156` | `mirap-s-omat.txt.xz` | 2.4 MB (38.0 MB unpacked) | `f1d50254711f09ad` |
| `mirap-m-omat.pt` | 5.9 MB | `26065b73dfb568b5` | `mirap-m-omat.txt.xz` | 9.4 MB (74.2 MB unpacked) | `6aea5271596cdab0` |
| `mirap-l-omat.pt` | 20.2 MB | `b3e130c76a462b33` | `mirap-l-omat.txt.xz` | 30.1 MB (152.2 MB unpacked) | `82bb012b27ffc4c2` |
| `mirap-xl-omat.pt` | 32.0 MB | `b7d9a4556428ffd3` | `mirap-xl-omat.txt.xz` | 47.4 MB (315.8 MB unpacked) | `e892f8f2ea32fc57` |
| `mirap-x-omat.pt` | 26.7 MB | `0cefa7fa2399797f` | – | |  |
| `mirap-s-oam.pt` | 1.3 MB | `3ffa1bedff156506` | `mirap-s-oam.txt.xz` | 2.4 MB (38.0 MB unpacked) | `9f7ed887ed2b5172` |
| `mirap-m-oam.pt` | 5.9 MB | `fad1b48f5b998234` | `mirap-m-oam.txt.xz` | 9.4 MB (74.2 MB unpacked) | `c272236fa9a503d2` |
| `mirap-l-oam.pt` | 20.2 MB | `c0a0ab42ccfc549d` | `mirap-l-oam.txt.xz` | 30.1 MB (152.2 MB unpacked) | `dd203c74974b5e8b` |
| `mirap-xl-oam.pt` | 32.0 MB | `9680739fa15124bc` | `mirap-xl-oam.txt.xz` | 47.4 MB (315.8 MB unpacked) | `419a36b1cf4f01b2` |
| `mirap-x-oam.pt` | 26.7 MB | `ecae28d650fd23d4` | – | |  |
| `mirap-s-mptrj.pt` | 1.4 MB | `d35e0af79a4152f7` | `mirap-s-mptrj.txt.xz` | 2.4 MB (38.3 MB unpacked) | `f5e60a9b424f8ba0` |
| `mirap-m-mptrj.pt` | 6.0 MB | `1214ebee927e7d91` | `mirap-m-mptrj.txt.xz` | 9.5 MB (74.4 MB unpacked) | `5a3c2c9f9f4ed2e4` |
| `mirap-l-mptrj.pt` | 20.2 MB | `c3c0662571bdae19` | `mirap-l-mptrj.txt.xz` | 30.3 MB (152.5 MB unpacked) | `373911bb04e4e48d` |
| `mirap-xl-mptrj.pt` | 32.0 MB | `f96abbaf6ca6b254` | `mirap-xl-mptrj.txt.xz` | 48.0 MB (316.0 MB unpacked) | `72f0e35e480bf0dd` |
| `mirap-x-mptrj.pt` | 26.9 MB | `f983ae1b1d6aef75` | – | |  |
| `mirap-s-matpes-pbe.pt` | 1.3 MB | `d87883c1135f6bd6` | `mirap-s-matpes-pbe.txt.xz` | 2.4 MB (38.0 MB unpacked) | `2c318e4de93806c0` |
| `mirap-m-matpes-pbe.pt` | 5.9 MB | `a0f4c82db1ecfd0e` | `mirap-m-matpes-pbe.txt.xz` | 9.4 MB (74.1 MB unpacked) | `054dd6769f5ee9cb` |
| `mirap-l-matpes-pbe.pt` | 20.2 MB | `16d210d6fa5ae446` | `mirap-l-matpes-pbe.txt.xz` | 30.2 MB (152.3 MB unpacked) | `68274a909ffd71a3` |
| `mirap-xl-matpes-pbe.pt` | 33.8 MB | `0074adfdc19fda6b` | `mirap-xl-matpes-pbe.txt.xz` | 49.9 MB (322.4 MB unpacked) | `c51ba701785da2e0` |
| `mirap-x-matpes-pbe.pt` | 26.9 MB | `44f20b96ad2b4883` | – | |  |
| `mirap-s-matpes-r2scan.pt` | 1.3 MB | `eafc64ac953347aa` | `mirap-s-matpes-r2scan.txt.xz` | 2.4 MB (38.0 MB unpacked) | `b08de485508ad423` |
| `mirap-m-matpes-r2scan.pt` | 5.9 MB | `d01f67b1f1d6ecb2` | `mirap-m-matpes-r2scan.txt.xz` | 9.4 MB (74.1 MB unpacked) | `7ba789494dc57923` |
| `mirap-l-matpes-r2scan.pt` | 20.2 MB | `84c8256f0df9df6d` | `mirap-l-matpes-r2scan.txt.xz` | 30.2 MB (152.3 MB unpacked) | `25b1b84960940ebd` |
| `mirap-xl-matpes-r2scan.pt` | 33.8 MB | `e1b53ff5d0caf005` | `mirap-xl-matpes-r2scan.txt.xz` | 49.9 MB (322.3 MB unpacked) | `20026b44069a7c9c` |
| `mirap-x-matpes-r2scan.pt` | 26.9 MB | `850ab6dc9a41aab5` | – | |  |
| `mirap-s-spice.pt` | 1.2 MB | `eb6b53e1a6471a8d` | `mirap-s-spice.txt.xz` | 1.6 MB (5.1 MB unpacked) | `3b8e936c9ce69f3a` |
| `mirap-m-spice.pt` | 5.7 MB | `ec627862c4a1cbe2` | `mirap-m-spice.txt.xz` | 8.0 MB (24.4 MB unpacked) | `bd76bd9571ee83c3` |
| `mirap-l-spice.pt` | 19.7 MB | `b51abfd365d7368f` | `mirap-l-spice.txt.xz` | 28.1 MB (85.6 MB unpacked) | `3d282bb589c43aad` |
| `mirap-xl-spice.pt` | 32.9 MB | `b555542a4c9e012a` | `mirap-xl-spice.txt.xz` | 46.7 MB (144.6 MB unpacked) | `da5aa75b4e3e178d` |
| `mirap-x-spice.pt` | 26.4 MB | `99e2e8179b0fb60a` | – | |  |
| `mirap-m-spice2.pt` | 5.7 MB | `8d5b0804f711357b` | `mirap-m-spice2.txt.xz` | 8.0 MB (24.4 MB unpacked) | `42c0f0a759672900` |
| `mirap-xl-spice2.pt` | 32.9 MB | `9e8be70bc04ad0e4` | `mirap-xl-spice2.txt.xz` | 46.7 MB (144.6 MB unpacked) | `b9d3e92597d2c755` |
| `mirap-s-unep16.pt` | 0.2 MB | `b985ccdc0f5ccd38` | `mirap-s-unep16.txt.xz` | 0.3 MB (1.7 MB unpacked) | `4ce9072b92c3d1f3` |
| `mirap-m-unep16.pt` | 0.8 MB | `bcea06857ef8bd72` | `mirap-m-unep16.txt.xz` | 1.1 MB (4.7 MB unpacked) | `16e449c3669c21f9` |

`manifest.json` lists every file of both releases with its tier, dataset, number of elements and full sha256.

## Training data

Please cite the datasets of the models you use:

1. OMat24 (and sAlex): L. Barroso-Luque et al., *Nat. Comput. Sci.* **6**, 642 (2026).
   [doi:10.1038/s43588-026-00996-w](https://doi.org/10.1038/s43588-026-00996-w)
2. MPtrj: B. Deng et al., *Nat. Mach. Intell.* **5**, 1031 (2023).
   [doi:10.1038/s42256-023-00716-3](https://doi.org/10.1038/s42256-023-00716-3)
3. Alexandria: J. Schmidt et al., *Mater. Today Phys.* **48**, 101560 (2024).
   [doi:10.1016/j.mtphys.2024.101560](https://doi.org/10.1016/j.mtphys.2024.101560)
4. MatPES: A. D. Kaplan et al., arXiv:2503.04070 (2025).
5. SPICE: P. Eastman et al., *Sci. Data* **10**, 11 (2023).
   [doi:10.1038/s41597-022-01882-6](https://doi.org/10.1038/s41597-022-01882-6)
6. MACE-OFF: D. P. Kovács et al., *J. Am. Chem. Soc.* **147**, 17598 (2025).
   [doi:10.1021/jacs.4c07099](https://doi.org/10.1021/jacs.4c07099)
7. UNEP-v1: K. Song et al., *Nat. Commun.* **15**, 10208 (2024).
   [doi:10.1038/s41467-024-54554-x](https://doi.org/10.1038/s41467-024-54554-x)

## License

The model files are licensed under [CC BY 4.0](LICENSE) (Creative Commons Attribution 4.0 International). The
mirap code is licensed under the Mozilla Public License 2.0.
