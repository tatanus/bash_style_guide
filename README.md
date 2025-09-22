# Bash Style Guide

This guide defines the style, structure, and best practices for writing safe, maintainable, and portable **Bash scripts**.  
It unifies formatting rules enforced by **shfmt** and safety recommendations enforced by **shellcheck**, alongside custom rules for consistency.

---

## Preface

This style guide aims to:
- Make scripts **reliable** by reducing common pitfalls.
- Keep scripts **consistent** with automated formatting (`shfmt`) and linting (`shellcheck`).
- Provide **clear, enforceable rules** instead of relying on "vibes".

---

## Formatting (shfmt Rules)

Scripts must be formatted using:

```bash
shfmt -i 4 -ci -bn -kp -sr -ln bash
```

### Rules Applied

- **Indentation:** 4 spaces (no tabs).  
- **Switch/case:** Case branches are indented.  
- **Binary ops:** Place operators at the beginning of continued lines.  
- **Keep column alignment:** shfmt will preserve aligned assignments and arguments.  
- **Space redirects:** `> file` not `>file`.  
- **Line length:** max 80 columns.  
- **Language:** Scripts must explicitly target **bash** (`#!/usr/bin/env bash`).  

Example:

```bash
# ✅ Correct
for file in *; do
    if [[ -f "${file}" ]] && grep -q "TODO" "${file}"; then
        echo "TODO found in ${file}"
    fi
done
```

---

## Safety & Strict Mode

### Shebang
Always use:
```bash
#!/usr/bin/env bash
```

### Strict Mode
Every script must begin with:
```bash
set -uo pipefail
IFS=$'\n\t'
```

- `-u` → treat unset variables as errors.  
- `-o pipefail` → fail pipelines on the rightmost non-zero command.  
- `IFS=$'\n\t'` → prevent accidental word-splitting.  

### No `set -e`
Do **not** use `set -e`. Handle errors explicitly with `||` checks.

```bash
# ✅ Correct
cd "/important/dir" || {
    error "Failed to change directory"
    exit 1
}

# ❌ Wrong
set -e
cd "/important/dir"
rm file   # could run in the wrong directory if cd failed
```

---

## Functions

- Always use `function snake_case_name() { ... }`.  
- Always declare **locals explicitly** inside functions.  
- Globals must be **readonly** or prefixed clearly (`__scriptname_var`).  

```bash
# ✅ Correct
function process_file() {
    local file="${1}"
    [[ ! -f "${file}" ]] && return 1
    echo "Processing ${file}"
}
```

---

## Variables

### Naming
- **snake_case** for variables and functions.  
- **UPPERCASE** only for readonly constants (`_PASS`, `_FAIL`).  
- Prefix library globals with `__`.  

### Quoting
- Always quote variables: `"${var}"`.  
- Quote even when “safe” (consistency prevents mistakes).  

```bash
# ✅ Correct
echo "User: ${user}"

# ❌ Wrong
echo $user
```

### Constants
- Use `readonly` for values that must not change.

```bash
readonly SCRIPT_VERSION="1.0.0"
readonly _PASS=0
readonly _FAIL=1
```

---

## Shellcheck Gotchas

These are **common errors and unsafe practices flagged by shellcheck**.

### `$*` vs `$@`
- Use `"$@"` to forward args safely.  
- `$*` collapses args into one string.

```bash
# ✅ Correct
some_command "$@"

# ❌ Wrong
some_command $*
```

### Always Quote Variables
```bash
# ✅ Correct
rm -- "${file}"

# ❌ Wrong
rm $file
```

### Use `[[ ... ]]` over `[ ... ]`
```bash
# ✅ Correct
if [[ -n "${var}" ]]; then
    echo "Variable is set"
fi

# ❌ Wrong
if [ -n "${var}" ]; then
    echo "Variable is set"
fi
```

### Avoid `eval`
Never use `eval`. Use arrays or indirect expansion instead.

```bash
# ❌ Wrong
eval "rm -rf ${path}"

# ✅ Correct
rm -rf -- "${path}"
```

### Avoid Useless Cat
```bash
# ✅ Correct
grep "foo" file

# ❌ Wrong
cat file | grep "foo"
```

### Never Parse `ls`
```bash
# ✅ Correct
for f in *; do
    echo "${f}"
done

# ❌ Wrong
for f in $(ls); do
    echo "${f}"
done
```

### Use `read -r`
Always prevent backslash interpretation.

```bash
while IFS= read -r line; do
    echo "${line}"
done < file
```

### Redirects with Space
```bash
# ✅ Correct
echo "log" > file

# ❌ Wrong
echo "log" >file
```

### Arithmetic with `(( ))`
```bash
# ✅ Correct
if ((count > 5)); then
    echo "Too many items"
fi

# ❌ Wrong
if [[ ${count} -gt 5 ]]; then
    echo "Too many items"
fi
```

---

## Builtins Preferred

- Prefer Bash builtins (`[[ ]]`, `(( ))`, `mapfile`, arrays).  
- Avoid forks to `grep`, `awk`, `sed` unless necessary.  

```bash
# ✅ Correct
mapfile -t lines < file
echo "First line: ${lines[0]}"
```

---

## Logging (Recommended)

Scripts may use structured, colorized logging with levels:
- `INFO`, `WARN`, `ERROR`, `FAIL`, `PASS`, `DEBUG`, `VDEBUG`

```bash
info "Starting script..."
warn "This might take a while"
error "Missing dependency: curl"
```

- Color controlled by `ENABLE_COLOR=1`.  
- File logging controlled by `ENABLE_FILE_LOGGING=1`.  

---

## Documentation (Recommended)

Every script should include a **header block**:

```bash
###############################################################################
# NAME         : myscript.sh
# DESCRIPTION  : Short description
# AUTHOR       : Your Name
# DATE CREATED : YYYY-MM-DD
###############################################################################
# EDIT HISTORY:
# DATE       | EDITED BY   | DESCRIPTION OF CHANGE
# -----------|-------------|-----------------------------------------------
# 2025-09-22 | Your Name   | Initial creation
###############################################################################
```

Every function should include **proc-docs**:

```bash
###############################################################################
# say_hello
#------------------------------------------------------------------------------
# Purpose  : Print a greeting
# Arguments:
#   $1 : Name (string, required)
# Returns : 0 on success; 1 on error
###############################################################################
function say_hello() {
    local name="${1:-}"
    [[ -z "${name}" ]] && return 1
    echo "Hello, ${name}"
}
```

---

## Prohibited Practices

- ❌ `eval`  
- ❌ Parsing `ls`  
- ❌ Useless use of `cat`  
- ❌ GNU-only options (`grep -P`, `sed -r`, etc.)  
- ❌ Depending on unquoted expansions  

---

## References

- [BashGuide](https://mywiki.wooledge.org/BashGuide)  
- [Bash Pitfalls](https://mywiki.wooledge.org/BashPitfalls)  
- [BashFAQ](https://mywiki.wooledge.org/BashFAQ)  
- [ShellCheck Wiki](https://github.com/koalaman/shellcheck/wiki)  
- [shfmt](https://github.com/mvdan/sh)  
- [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html)  
- [Advanced Bash-Scripting Guide (TLDP)](https://tldp.org/LDP/abs/html/)  

---

## License

MIT License
