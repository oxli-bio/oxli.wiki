Install in developer mode.

```bash
# Clone project repo (or your own fork)
git clone git@github.com:dib-lab/oxli.git && cd oxli

# Create conda dev environment
mamba env create -f environment.yml -n oxli

# Install in development mode
pip install -e '.[test]'
```

```bash
# Checkout new branch
git checkout -b dev_new_feature

# Edit src/lib.rs
# Go make some changes to the rust library.

# Check formatting
cargo fmt

# Build and install python module
maturin develop

# Run tests
pytest src/python/tests/
```