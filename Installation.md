# Installation

## Requirements

- `htslib` development headers (`pkg-config --cflags --libs htslib` must work)
- `ncbi-blast++/2.10.0`
- C++ toolchain with `make`

## Install htslib

- Ubuntu/Debian: `sudo apt-get install libhts-dev`
- CentOS/RHEL/Fedora: `sudo yum install htslib-devel`
- macOS (Homebrew): `brew install htslib`
- Conda: `conda install -c bioconda htslib`

## Install PALMER

```bash
git clone https://github.com/WeichenZhou/PALMER.git
cd PALMER
make
```

## Verify

```bash
pkg-config --libs htslib
./PALMER --help
```
