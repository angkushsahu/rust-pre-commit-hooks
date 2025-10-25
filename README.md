# Set up instructions

Pre-commit and pre-push hooks for any rust project along with instructions on how to use them.

From the terminal, execute the following command:

```bash
touch .git/hooks/pre-commit
```

Now, copy paste the following contents to this newly created pre-commit file

```bash
#!/bin/sh

set -eu

# formatting variables
GREEN='\033[0;32m'
RED='\033[0;31m'
NC='\033[0m' # No Color
BOLD=$(tput bold)
NORM=$(tput sgr0)

echo "Running pre-commit checks..."

# cargo check hook
if ! cargo check --workspace
then
    echo -e "cargo check: ......... ${RED}nok${NC}"
    echo -e "${RED}Pre-commit: Issues detected when calling 'cargo check'."
    exit 1
fi

echo -e "cargo check: ......... ${GREEN}ok${NC}"

# cargo rustfmt hook
if ! cargo fmt -- --check
then
    echo -e "cargo rustfmt: ....... ${RED}nok${NC}"
    echo -e "${RED}Pre-commit: Failed to format code with rustfmt."
    exit 1
fi

echo -e "cargo rustfmt: ....... ${GREEN}ok${NC}"

# cargo clippy hook
if ! cargo clippy --all-targets -- -D warnings
then
    echo -e "cargo clippy: ........ ${RED}nok${NC}"
    echo -e "${RED}Pre-commit: Issues detected by clippy."
    exit 1
fi

echo -e "cargo clippy: ........ ${GREEN}ok${NC}"

# cargo test hook
if ! cargo test
then
    echo -e "cargo test: .......... ${RED}nok${NC}" 
    echo -e "${RED}Pre-commit: Issues were detected when running the test suite." 
    exit 1
fi

echo -e "cargo test: .......... ${GREEN}ok${NC}"

echo -e "\n${GREEN}${BOLD}Success: ${NC}${NORM}All pre-commit checks passed ✅\n"

exit 0
```

After this step, execute the following command

```bash
chmod +x .git/hooks/pre-commit
```

And finally, if you want to test the pre-commit hooks, run the following command from the terminal (Optional):

```bash
bash .git/hooks/pre-commit
```

And, finally, if you want to add a pre-push hook for your repository, create a pre-push file and copy the same contents of the pre-commit hook to the pre-push file, or simply run the following command:

```bash
cp .git/hooks/pre-commit .git/hooks/pre-push
chmod +x .git/hooks/pre-push
```

**_That's it 🥳_**
