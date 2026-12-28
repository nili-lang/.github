<p align="center">
  <a href="https://github.com/nili-lang/nili"><img src="https://raw.githubusercontent.com/nili-lang/nili/main/docs/logo/hero.svg" width="100%" alt="Nili. Memory safe, with no garbage collector and no lifetimes to write. A blue seal bobs in the waves next to the name."></a>
</p>

<p align="center">
  <a href="https://www.nili-lang.org/play"><b>Try it in your browser</b></a> &nbsp;&nbsp;&nbsp;
  <a href="https://www.nili-lang.org/install"><b>Install</b></a> &nbsp;&nbsp;&nbsp;
  <a href="https://www.nili-lang.org/book"><b>Book</b></a> &nbsp;&nbsp;&nbsp;
  <a href="https://www.nili-lang.org/discord"><b>Discord</b></a>
</p>

Nili is a small language that compiles to native code. It is [about as fast as Rust](https://github.com/nili-lang/nili#fast),
[light on memory](https://github.com/nili-lang/nili#and-light), and when something fails halfway, `undo` takes it back:

```go
undo {
    to.balance += amount;
    take(from, amount)?;    // an error here, and the line above never happened
}
```

| Repository | What is in it |
| :-- | :-- |
| [nili](https://github.com/nili-lang/nili) | the compiler, written in Nili, and the standard library |
| [packages](https://github.com/nili-lang/packages) | what `nili add` finds by name |
| [vscode](https://github.com/nili-lang/vscode) | the extension for VS Code |
| [sqlite](https://github.com/nili-lang/sqlite) | SQLite for Nili |
| [nili-book](https://github.com/nili-lang/nili-book) | the book, to print or read as a PDF |
| [website](https://github.com/nili-lang/website) | nili-lang.org |
