# DaoLSST — DAOPHOT IV package

PSF photometry for Rubin/LSST images with Peter Stetson's **DAOPHOT** and **ALLSTAR**,
packaged to compile out of the box on the **Rubin Science Platform (RSP)**.

This repository contains everything you need to install DAOPHOT for DaoLSST.
The notebooks and tutorials live in separate repositories:

- **DaoLSST-DP1** — notebooks and examples for Data Preview 1 *(coming soon)*
- **DaoLSST-DP2** — notebooks and examples for Data Preview 2 *(coming soon)*

---

## Contents

| File | Description | Where to find it |
|---|---|---|
| `README.md` | This guide | Repository |
| `INSTALL` | Short installation notes | Repository |
| `DaophotIV.md5` | Checksums to verify the download | Repository and [**Releases**](../../releases/latest) |
| `opt/daophot.opt`, `opt/allstar.opt`, `opt/photo.opt` | Example option files | Repository |
| `DaophotIV.tar.gz.part_00`, `DaophotIV.tar.gz.part_01` | The package, split in two parts (~194 MB each) | [**Releases**](../../releases/latest) |

The package is split because GitHub does not allow files larger than 100 MB inside a repository.
Everything needed for the installation (the two parts and `DaophotIV.md5`) is in the same Release.

### What the package includes

- Source code of DAOPHOT IV, ALLSTAR and `separation`
- Pre-built libraries (CFITSIO, IMFORT, ...) for Linux x86_64 and macOS
- The MESA SDK with `gfortran`, so **you do not need to install a Fortran compiler**
- Stetson's original manual: `daophotii.pdf`

## Requirements

- A terminal on the RSP, or any Linux x86_64 machine (tested on the RSP)
- About 2 GB of free disk space during installation

---

## Installation

### 1. Download the files

**Option A — directly from the RSP terminal** (recommended)

Open a terminal in JupyterLab (*File → New → Terminal*) and run:

```bash
mkdir -p ~/daophot && cd ~/daophot

wget https://github.com/USER/REPO/releases/latest/download/DaophotIV.md5
wget https://github.com/USER/REPO/releases/latest/download/DaophotIV.tar.gz.part_00
wget https://github.com/USER/REPO/releases/latest/download/DaophotIV.tar.gz.part_01
```

**Option B — through your browser**

Download the three files from the [Releases](../../releases/latest) page and upload them to a folder
in your RSP session with the JupyterLab upload button (↑).

### 2. Verify and join the parts

From the folder where you downloaded the files:

```bash
ls -l                                         # only the needed files in the directory
md5sum -c DaophotIV.md5 --ignore-missing      # each part should say OK
cat DaophotIV.tar.gz.part_* > DaophotIV.tar.gz
md5sum -c DaophotIV.md5                       # all OK
tar -xzf DaophotIV.tar.gz
```

If a part does not say `OK`, download it again.

### 3. Compile

```bash
cd DaophotIV
. mesasdk.sh      # sets up the compiler and the libraries
make
```

### 4. Check the installation

```bash
ls bin/
```

You should see `daophot`, `allstar` and `separation`.

### 5. (Optional) Call the programs from any folder

Add the `bin` folder to your `PATH` so you do not have to type the full path every time:

```bash
echo 'export PATH="$HOME/daophot/DaophotIV/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
which daophot     # should print the path to the executable
```

If you installed in a different folder, replace `$HOME/daophot/DaophotIV` with your path.
Alternatively, use the full path (`<path>/bin/daophot`), an alias, a symbolic link,
or copy the executables to your working directory.

---

## Option files

DAOPHOT and ALLSTAR read their parameters from `.opt` files **in the working directory**.
Copy the examples from the `opt/` folder to the folder where you run the photometry:

```bash
cp opt/*.opt /path/to/your/working/directory/
```

| File | Parameter | Meaning |
|---|---|---|
| `daophot.opt` | `FW` | FWHM of the stars (pixels) |
| | `FI` | Fitting radius (pixels) |
| | `PS` | PSF radius (pixels) |
| | `TH` | Detection threshold (σ) |
| | `GA` | Gain (e⁻/ADU) |
| | `RE` | Readout noise (ADU) |
| | `LO`, `HI` | Lowest and highest good data values |
| | `AN` | Analytic PSF model |
| | `VA` | Variation of the PSF across the image |
| | `EX` | Extra PSF cleaning passes |
| | `WA` | Amount of output shown on screen |
| `allstar.opt` | `FI` | Fitting radius (pixels) |
| | `IS`, `OS` | Inner and outer sky radius (pixels) |
| `photo.opt` | `A1` | Aperture radius (pixels) |
| | `IS`, `OS` | Inner and outer sky radius (pixels) |

> **Note:** the values in these files are examples. `GA`, `RE`, `HI` and `FW` depend on
> your images, so adjust them to your data.

For a full description of every parameter, see `daophotii.pdf` inside the package.

---

## Troubleshooting

| Problem | Solution |
|---|---|
| `Bad gfortran version... please source mesasdk.sh` | Run `. mesasdk.sh` from the `DaophotIV` folder before `make`. |
| `error while loading shared libraries` when running `daophot` | Run `. mesasdk.sh` in the same terminal session, then try again. |
| `md5sum` does not say `OK` | The download is incomplete or corrupted: download that file again. |
| `daophot: command not found` | Use the full path to `bin/daophot`, or follow step 5. |

---

## References

- Stetson, P. B. 1987, PASP, 99, 191 — DAOPHOT
- Stetson, P. B. & Harris, W. E. 1988, AJ, 96, 909 — ALLSTAR
- MESA SDK: <https://docs.mesastar.org/en/latest/>

## Contact

Please report any problem with the installation to:

- Massimo Dall'Ora — massimo.dallora@inaf.it
- Julio Olivares Carvajal — julio.olivarescarvajal@inaf.it

You can also open an [Issue](../../issues) in this repository.

## Credits

DAOPHOT and ALLSTAR were written by **Peter B. Stetson**.
The MESA SDK is developed by **Richard Townsend**.
