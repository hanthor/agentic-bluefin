# Homebrew Packager

How to create a Homebrew formula for any application.
This is the flagship skill — use it as the reference for writing new skills.

## When to Use This Skill

Use this skill when you need to create or update a Homebrew formula for any application, regardless of language or build system.

## Prerequisites

- Homebrew installed (`brew --version`)
- Source code or release URL for the package
- Understanding of the package's build system

## Instructions

### 1. Determine the Build Type

| Source Type | Formula Pattern |
|---|---|
| Go binary | `go_install` or `system "go", "build"` |
| Rust binary | `system "cargo", "install"` |
| Python package | `virtualenv_install_with_resources` |
| Pre-built binary | `bin.install` from release URL |
| Autotools/CMake | `system "./configure"` / `system "cmake"` |

### 2. Create the Formula Skeleton

```ruby
class ExampleTool < Formula
  desc "One-line description (max 80 chars, no article, no period)"
  homepage "https://example.com"
  url "https://github.com/org/repo/archive/refs/tags/v1.0.0.tar.gz"
  sha256 "abc123..."
  license "MIT"

  depends_on "go" => :build  # build-time dependency

  def install
    # Build instructions here
  end

  test do
    # Test block here — REQUIRED
  end
end
```

### 3. Language-Specific Patterns

#### Go Applications

```ruby
class MyGoTool < Formula
  desc "A useful Go tool"
  homepage "https://github.com/org/my-go-tool"
  url "https://github.com/org/my-go-tool/archive/refs/tags/v1.2.0.tar.gz"
  sha256 "abc123..."
  license "Apache-2.0"

  depends_on "go" => :build

  def install
    system "go", "build", *std_go_args(ldflags: "-s -w -X main.version=#{version}")
  end

  test do
    assert_match version.to_s, shell_output("#{bin}/my-go-tool --version")
  end
end
```

#### Rust Applications

```ruby
class MyRustTool < Formula
  desc "A useful Rust tool"
  homepage "https://github.com/org/my-rust-tool"
  url "https://github.com/org/my-rust-tool/archive/refs/tags/v2.0.0.tar.gz"
  sha256 "abc123..."
  license "MIT"

  depends_on "rust" => :build

  def install
    system "cargo", "install", *std_cargo_args
  end

  test do
    assert_match "my-rust-tool #{version}", shell_output("#{bin}/my-rust-tool --version")
  end
end
```

#### Pre-built Binaries (Linux)

```ruby
class MyTool < Formula
  desc "A useful tool distributed as a binary"
  homepage "https://github.com/org/my-tool"
  url "https://github.com/org/my-tool/releases/download/v1.0.0/my-tool-linux-amd64.tar.gz"
  sha256 "abc123..."
  license "Apache-2.0"

  def install
    bin.install "my-tool"
  end

  test do
    assert_match version.to_s, shell_output("#{bin}/my-tool version")
  end
end
```

### 4. Validate the Formula

```bash
# Check for style issues
brew audit --new-formula --strict ./Formula/my-tool.rb

# Install from source
brew install --build-from-source ./Formula/my-tool.rb

# Run the test block
brew test ./Formula/my-tool.rb
```

## Examples of Correctness

### Good: Minimal, focused formula from homebrew-core

```ruby
# From homebrew-core — clean, minimal, well-tested
class Just < Formula
  desc "Handy way to save and run project-specific commands"
  homepage "https://github.com/casey/just"
  url "https://github.com/casey/just/archive/refs/tags/1.40.0.tar.gz"
  sha256 "abc..."
  license "CC0-1.0"

  depends_on "rust" => :build

  def install
    system "cargo", "install", *std_cargo_args
    # Install shell completions
    generate_completions_from_executable(bin/"just", "--completions")
    # Install man page
    man1.install "man/just.1"
  end

  test do
    (testpath/"justfile").write <<~JUSTFILE
      default:
        echo "hello"
    JUSTFILE
    assert_match "hello", shell_output("#{bin}/just 2>&1")
  end
end
```

### Good: Checksum always present

```ruby
url "https://github.com/org/repo/archive/refs/tags/v1.0.0.tar.gz"
sha256 "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
```

### Good: Test block exercises real functionality

```ruby
test do
  # Actually runs the tool and checks output
  (testpath/"test.txt").write "hello world"
  assert_match "hello", shell_output("#{bin}/my-grep hello #{testpath}/test.txt")
end
```

## Anti-Patterns

### ❌ WRONG: Missing or trivial test block

```ruby
# BAD — test block that doesn't actually test anything
test do
  system "true"
end

# BAD — no test block at all (will fail brew audit)
```

**Why:** Homebrew requires test blocks.
A trivial `system "true"` will pass `brew audit` but provides no actual validation.

### ❌ WRONG: Hardcoded paths

```ruby
# BAD — hardcoded /usr/local path
def install
  bin.install "my-tool"
  system "cp", "config.yml", "/usr/local/etc/my-tool/"
end

# GOOD — use Homebrew's path helpers
def install
  bin.install "my-tool"
  etc.install "config.yml" => "my-tool/config.yml"
end
```

**Why:** Homebrew installs to different prefixes on different systems.
Always use `bin`, `lib`, `etc`, `share`, `man` helpers.

### ❌ WRONG: Description with leading article or trailing period

```ruby
# BAD
desc "A tool for managing containers."  # No leading article, no trailing period

# GOOD
desc "Tool for managing containers"
```

### ❌ WRONG: Missing sha256

```ruby
# BAD — brew audit will reject this
url "https://github.com/org/repo/archive/refs/tags/v1.0.0.tar.gz"
# sha256 missing!
```

### ❌ WRONG: Using `head` as the only install method

```ruby
# BAD — no stable URL, only HEAD
head "https://github.com/org/repo.git"
# Missing: url, sha256 for a stable release
```

## References

- [Homebrew Formula Cookbook](https://docs.brew.sh/Formula-Cookbook) — the official guide
- [Homebrew Acceptable Formulae](https://docs.brew.sh/Acceptable-Formulae) — what Homebrew will accept
- [homebrew-core](https://github.com/Homebrew/homebrew-core/tree/master/Formula) — production formulas to reference
- [Homebrew Ruby Style Guide](https://docs.brew.sh/Ruby-Style-Guide) — style conventions
