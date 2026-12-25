<p align="center">
  <a href="https://www.nili-lang.org">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nili-lang/nili/main/docs/logo/banner-dark.png">
      <img src="https://raw.githubusercontent.com/nili-lang/nili/main/docs/logo/banner.png" alt="Nili: memory safety from a single rule. A blue seal floats in the water.">
    </picture>
  </a>
</p>

<p align="center">
  Nili is a small, statically typed language that compiles to fast native code.<br>
  Memory safe, with no garbage collector and no lifetimes to write.
</p>

<p align="center">
  <a href="https://www.nili-lang.org"><b>Website</b></a> &nbsp;&nbsp;
  <a href="https://www.nili-lang.org/book"><b>Book</b></a> &nbsp;&nbsp;
  <a href="https://www.nili-lang.org/docs"><b>Language guide</b></a> &nbsp;&nbsp;
  <a href="https://github.com/nili-lang/nili"><b>Source</b></a>
</p>

## Install

Linux and macOS:

```sh
curl -fsSL https://www.nili-lang.org/install.sh | sh
```

Windows, in PowerShell:

```powershell
irm https://www.nili-lang.org/install.ps1 | iex
```

## When it fails, it never happened

```go
func send(from: &mut Account, to: &mut Account, amount: int) -> Result[int, String] {
    undo {
        to.balance += amount;
        take(from, amount)?;
    }
    return Ok(amount);
}
```

If `take` fails, the error leaves the `undo` block and the money goes back. A reference only lives for the call it is
passed to, so there is no lifetime to write. The [readme](https://github.com/nili-lang/nili#readme) has the whole
program and what else Nili does.

## Repositories

| Repository | What is in it |
| :-- | :-- |
| [nili](https://github.com/nili-lang/nili) | the compiler, the standard library and the language guide |
| [packages](https://github.com/nili-lang/packages) | the packages `nili add` finds by name |
| [nili-book](https://github.com/nili-lang/nili-book) | the book, to print or read as a PDF |
| [website](https://github.com/nili-lang/website) | nili-lang.org |
