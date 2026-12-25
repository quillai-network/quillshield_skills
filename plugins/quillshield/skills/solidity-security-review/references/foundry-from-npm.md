# A test tool from npm, for a contract without a project

For a contract that was pasted into a chat, a computer without Foundry, and a Hardhat 2 project, which has no fuzzer. Foundry and the Solidity compiler are on npm. So this also works in the workspace of a chat that can load packages but can't open other websites. The contract then gets the same tests as in a project.

Ask the user before you install anything: say what, where and why in one sentence. In a chat, for example: "I can set up Foundry in this chat's own workspace and attack these rules with 10,000 random calls. Nothing gets installed on your computer. Shall I?"

## 1. Set it up

It needs Node.js and takes a few seconds. Do it in a new folder, never in the user's project:

```sh
mkdir -p review/src review/test/mocks review/test/security && cd review
npm init -y > /dev/null
npm install --ignore-scripts --no-audit --no-fund @foundry-rs/forge@1.7.1 solc@0.8.28 @openzeppelin/contracts@5.6.1 @uniswap/v4-core@1.0.2

cat > solc-npm <<'EOF'
#!/usr/bin/env node
const solc = require("solc");
if (process.argv.includes("--version")) console.log("Version: " + solc.version());
else console.log(solc.compile(require("fs").readFileSync(0, "utf8")));
EOF
chmod +x solc-npm

cat > foundry.toml <<'EOF'
[profile.default]
solc = "./solc-npm"
libs = ["node_modules"]
remappings = ["forge-std/=node_modules/@uniswap/v4-core/lib/forge-std/src/"]
offline = true
[lint]
lint_on_build = false
EOF
```

What these are for:

- `@foundry-rs/forge` is Foundry's own package. Start the program by its path, as in step 3, because the name `forge` alone belongs to a different program on npm.
- `solc` is the compiler. Take the version that the contract's `pragma` names. `solc-npm` hands Foundry's requests on to it.
- `@openzeppelin/contracts`: take the version that the contract was written for. In 5, `Ownable` wants an owner in the constructor and a token changes its transfers in `_update`. In 4, that function is `_beforeTokenTransfer`.
- `@uniswap/v4-core` is there for one folder. It carries `forge-std`, the test library, which has no official package on npm.

Other libraries come from npm the same way: `@openzeppelin/contracts-upgradeable`, `solady`, `solmate`, `@uniswap/v3-core`, `@prb/math`. Their imports are found without another setting. `@chainlink/contracts` also wants files from GitHub. If it can't be installed, write the interface that the contract calls and a feed whose price the test can set.

Keep `--ignore-scripts`, name an exact version for each package, and install only libraries that you know. A contract from a stranger can import a package that was made to run code on the computer that installs it.

## 2. Put in the contract

Save it in `src/` exactly as the user gave it. The test file from [fuzzing.md](fuzzing.md) goes to `test/security/`, and a token that anyone can mint to `test/mocks/Token.sol`.

If the contract needs another one that the user left out, ask for it. If they don't have it, write the smallest version that does what the contract expects, and say in the report that this part is yours.

For a Hardhat 2 project, do all of this in a copy of the project instead, with the versions from its `package.json`, and add `src = "contracts"` to `foundry.toml`.

## 3. Run it

```sh
FOUNDRY_INVARIANT_RUNS=100 FOUNDRY_INVARIANT_DEPTH=100 $(ls node_modules/@foundry-rs/forge-*/bin/forge) test
```

That is 10,000 calls in a few seconds. If every rule holds, make it 500 runs. A chat can stop a command that takes too long. If that happens, run one test file at a time.

The workspace of a chat goes away with the chat. So give the user the tests and the fixes as files to download, or in the answer if the app can't do that.

This `forge-std` needs Solidity 0.8. For an older contract, leave the import out and declare the few functions that the test uses in an interface at `0x7109709ECfa91a80626fF3989D68f67F5b1DD12D`, where Foundry answers.

If npm can't be reached either, go through the rules by hand with three people and real numbers, and say in the report that nothing was run.
