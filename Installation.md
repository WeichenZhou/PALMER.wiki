## Required resources

- HTSlib **1.24 or newer** development headers/libraries, discoverable by `pkg-config` (e.g., libhts-dev or htslib-devel)
- ncbi-blast++/2.10.0 ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/ (Lower version will introduce fatal bugs.)

## Installing htslib

PALMER 2.3.5 requires HTSlib **1.24 or newer**. Install it before running `make` and verify the version with the commands below.

Common options (verify that your package repository provides version 1.24 or newer):

- Ubuntu/Debian: `sudo apt-get install libhts-dev`
- CentOS/RHEL/Fedora: `sudo yum install htslib-devel`
- Homebrew (macOS): `brew install htslib`
- Conda: `conda install -c bioconda 'htslib>=1.24'`

From an [official release](https://github.com/samtools/htslib/releases/tag/1.24), for example version 1.24:

```bash
curl -fLO https://github.com/samtools/htslib/releases/download/1.24/htslib-1.24.tar.bz2
tar -xjf htslib-1.24.tar.bz2
cd htslib-1.24
./configure
make
sudo make install
```

Verify the installed version and build flags:

```bash
pkg-config --modversion htslib
pkg-config --atleast-version=1.24 htslib
pkg-config --cflags --libs htslib
```

For a custom installation, set `PKG_CONFIG_PATH` to its `lib/pkgconfig` directory. Rebuild PALMER with `make -B` after selecting a different HTSlib installation.

## Download and Install

Install HTSlib 1.24 or newer so that the version and build-flag checks above succeed.

```bash
git clone https://github.com/WeichenZhou/PALMER.git
cd PALMER
make
```
