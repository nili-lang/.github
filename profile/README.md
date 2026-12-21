<div align="center">

<img src="https://raw.githubusercontent.com/nili-lang/nili/main/docs/logo/nili.svg" alt="Nili's logo, a blue seal" width="180">

# Nili

**Memory safe. No garbage collector. No lifetimes. One rule.**

*A reference only lives for the call it is passed to.*

[![release](https://img.shields.io/github/v/release/nili-lang/nili?color=2f6fdf&label=release)](https://github.com/nili-lang/nili/releases/latest)
[![ci](https://img.shields.io/github/actions/workflow/status/nili-lang/nili/ci.yml?branch=main&label=ci)](https://github.com/nili-lang/nili/actions)
![linux](https://img.shields.io/badge/linux-x86__64-1f2937)
![macos](https://img.shields.io/badge/macos-arm64-1f2937)
![windows](https://img.shields.io/badge/windows-x86__64-1f2937)

[**Get it**](https://github.com/nili-lang/nili/releases/latest) ·
[**The book**](https://github.com/nili-lang/nili-book) ·
[**Language guide**](https://github.com/nili-lang/nili/blob/main/docs/language.md) ·
[**Why Nili**](https://github.com/nili-lang/nili/blob/main/docs/why.md)

</div>

---

```nili
struct Account { owner: String, balance: int }

struct Bank { accounts: Vec[Account] }

impl Bank {
    func take(mut self, i: int, amount: int) -> Result[int, String] {
        if self.accounts[i].balance < amount {
            return Err(f"{self.accounts[i].owner} is short");
        }
        self.accounts[i].balance -= amount;
        return Ok(amount);
    }

    // all or nothing: a failing ? takes back every change in the block
    func send(mut self, from: int, to: int, amount: int) -> Result[int, String] {
        undo {
            self.accounts[to].balance += amount;
            self.take(from, amount)?;
        }
        return Ok(amount);
    }
}

func main() {
    mut bank = Bank { accounts: Vec.from([
        Account { owner: String.from("ada"), balance: 100 },
        Account { owner: String.from("linus"), balance: 5 },
    ]) };
    print(bank.send(1, 0, 50));
    print(bank.accounts);
}
```

```
$ nili run bank.nili
Err("linus is short")
[Account { owner: "ada", balance: 100 }, Account { owner: "linus", balance: 5 }]
```

The money ada was about to get went back. Nothing was left half done, and nobody wrote a `Show`.

---

### What you get

|   |   |
|---|---|
| 🦭 **Single owners** | Every value that owns memory has one owner. Passing it moves it, the owner frees it. No GC, no lifetimes to write. |
| ↩️ **`undo { }`** | A block that fails puts back everything it changed: fields, `&mut` parameters, globals, even what the functions it called changed. |
| 🧵 **Threads without data races** | `thread.map`, `thread.each` and `thread.both` spread work over the cores, and the checker proves no two threads touch the same variable. |
| 🔁 **Crashes you can replay** | Run with `NILI_RECORD=crash.rec`, and `nili replay` runs the panic again on the same args, stdin, files, environment and clock. |
| 🔒 **Capabilities** | `nili caps --deny network,programs app.nili` fails the build if the program could reach what you said it can't. |
| ⚠️ **`ikwid { }`** | *I know what I'm doing.* Raw memory and C live inside it, so every unchecked line is one search away. |
| 🧰 **Kernels too** | `--freestanding` for x86_64, aarch64 and riscv64, with `String`, `Vec` and `Map` still working. |
| 🤖 **Made for coding agents** | `nili mcp` is an MCP server, `check --json` and `test --json` give results a program reads, and `nili docs` is the whole language on a few pages. |
| 🪞 **Self hosted** | The compiler is written in Nili, builds itself through LLVM and links programs on its own. No C compiler needed. |

```nili
import std.thread;

func collatz(n: int) -> int {
    mut x = n;
    mut steps = 0;
    while x != 1 {
        if x % 2 == 0 { x = x / 2; } else { x = 3 * x + 1; }
        steps += 1;
    }
    return steps;
}

func main() {
    // every core gets a share, the checker proves no two threads touch the same variable
    steps = thread.map(10, func(i: int) -> int { return collatz(i + 1); });
    print(steps);   // [0, 1, 7, 2, 5, 8, 16, 3, 19, 6]
}
```

---

### Get going

```sh
curl -fsSL https://github.com/nili-lang/nili/releases/download/v0.5.0/nili-v0.5.0-linux-x86_64.tar.gz | tar xz
./nili-v0.5.0-linux-x86_64/nili run hello.nili
```

macOS and Windows builds are on the [releases page](https://github.com/nili-lang/nili/releases/latest). Using Claude Code?

```sh
nili new app       # a project with the MCP server and a check after every edit already set up
```

---

### Repositories

| | |
|---|---|
| [**nili**](https://github.com/nili-lang/nili) | the compiler, the runtime, the standard library and the language guide |
| [**nili-book**](https://github.com/nili-lang/nili-book) | *The Nili Book*: the language step by step, every program in it checked against the compiler |

<div align="center">

<sub>Errors come with a <code>help:</code> line. Warnings tell you about the mut you didn't need. <code>print</code> shows anything.</sub>

</div>
