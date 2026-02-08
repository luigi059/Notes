# Mathcad Cheat Sheet

## Entering Expressions

| Action | How |
|---|---|
| Type a variable name | Just type it (e.g., `x`, `mass`, `v0`) |
| Assign a value | `:=` (type `:` to get the definition operator) |
| Evaluate / display result | `=` (type `=` after an expression) |
| Global definition | `~` or use the `≡` operator |
| Insert text region | Click outside any math region and start typing |
| Insert math region | Click in whitespace and type an expression |

## Common Operators & Shortcuts

| Operator | Keyboard Shortcut | Description |
|---|---|---|
| `:=` | `:` | Definition (assign) |
| `=` | `=` | Evaluate |
| `+`, `-`, `*`, `/` | Standard keys | Arithmetic |
| `^` | `^` | Exponent |
| `√` | `\` | Square root |
| nth root | `Ctrl+\` | nth root |
| Absolute value | `\|` | `|x|` |
| Factorial | `!` | n! |
| Parentheses | `(` `)` | Grouping |
| Subscript (variable) | `.` (period) | e.g., `v.0` → v₀ |
| Literal subscript | `[` | Array index (0-based or 1-based) |
| Greek letters | Type name + `Ctrl+G` | e.g., type `a` then `Ctrl+G` → α |
| Infinity | `Ctrl+Shift+Z` | ∞ |
| Prime (derivative) | `Ctrl+F7` | f′(x) |

## Greek Letters (Quick Reference)

Type the Latin equivalent then press **Ctrl+G**:

| Type | Get | Type | Get |
|---|---|---|---|
| a | α | n | ν |
| b | β | p | π |
| g | γ | r | ρ |
| d | δ | s | σ |
| e | ε | t | τ |
| q | θ | f | φ |
| l | λ | w | ω |
| m | μ | D | Δ |

## Calculus

| Operation | Shortcut | Usage |
|---|---|---|
| Definite integral | `Shift+7` (&) | ∫ₐᵇ f(x) dx |
| Indefinite integral | `Ctrl+I` | ∫ f(x) dx |
| Derivative | `?` or `Shift+/` | d/dx f(x) |
| nth derivative | `Ctrl+Shift+/` | dⁿ/dxⁿ f(x) |
| Summation | `Ctrl+Shift+4` | Σ |
| Product | `Ctrl+Shift+3` | Π |
| Limit | From Calculus toolbar | lim |

## Matrices & Vectors

| Action | Shortcut |
|---|---|
| Insert matrix/vector | `Ctrl+M` (then specify rows × cols) |
| Matrix transpose | `Ctrl+1` |
| Matrix inverse | `^-1` |
| Dot product | `*` between two vectors |
| Cross product | `Ctrl+8` |
| Column index | `Ctrl+6` |
| Determinant | `\|M\|` |
| Identity matrix | `identity(n)` |

## Built-in Functions (Selection)

### Math Functions
- `sin(x)`, `cos(x)`, `tan(x)`, `asin(x)`, `acos(x)`, `atan(x)`
- `exp(x)`, `ln(x)`, `log(x)` (base 10), `log(x, base)`
- `sqrt(x)`, `abs(x)`, `floor(x)`, `ceil(x)`, `round(x, n)`
- `mod(a, b)`, `max(a,b)`, `min(a,b)`

### Matrix Functions
- `rows(M)`, `cols(M)` — dimensions
- `identity(n)` — n×n identity matrix
- `eigenvals(M)`, `eigenvecs(M)`
- `rank(M)`, `tr(M)` — rank and trace
- `augment(A, B)`, `stack(A, B)` — join matrices
- `submatrix(M, r1, r2, c1, c2)`
- `sort(v)`, `reverse(v)`, `length(v)`

### Solving & Optimization
- `root(f(x), x)` — find root
- `root(f(x), x, a, b)` — find root in interval [a,b]
- `polyroots(v)` — roots of polynomial
- `Find(x)` — used inside Solve Block
- `Minimize(f, x1, x2, ...)` / `Maximize(f, x1, x2, ...)`

### Statistics
- `mean(v)`, `median(v)`, `stdev(v)`, `var(v)`
- `corr(x, y)`, `cvar(x, y)`
- `dnorm(x, μ, σ)`, `pnorm(x, μ, σ)`, `qnorm(p, μ, σ)`
- `dbinom(k, n, p)`, `dpois(k, λ)`
- `histogram(intervals, data)`
- `linfit(vx, vy, F)`, `expfit(vx, vy)`, `lnfit(vx, vy)`

## Range Variables

```
x := 0, 0.1 .. 10
```

This creates x = 0, 0.1, 0.2, …, 10. The `..` is typed with `;`.

| Syntax | Meaning |
|---|---|
| `x := a .. b` | Range from a to b, step 1 |
| `x := a, a+Δ .. b` | Range from a to b, step Δ |
| Type `;` | Produces the range operator `..` |

## Solve Blocks

```
Given
    (initial guesses above)
    constraint 1
    constraint 2
    ...
Find(x, y, ...)
```

- **Given** keyword starts the block
- Use **bold equals** (`Ctrl+=`) for constraint equations
- **Find(vars)** returns the solution
- Can also use **Minerr(vars)** for approximate solutions

## Units

Mathcad has built-in unit support:

| Example | Notes |
|---|---|
| `v := 60·mph` | Assign with units |
| `F := m·a` | Units propagate automatically |
| `x =` then click unit placeholder | Choose display units |
| `m`, `kg`, `s`, `N`, `J`, `W`, `Pa` | Common built-in units |
| `kN`, `MPa`, `kJ`, `mm` | Prefixed units available |

To convert: just evaluate and select the desired display unit from the unit placeholder.

## Programming (Mathcad Prime / Mathcad 15)

| Construct | Description |
|---|---|
| `←` | Local assignment (in programs) |
| `if` | Conditional |
| `else if` / `otherwise` | Else branch |
| `for` | For loop |
| `while` | While loop |
| `break` | Exit loop |
| `continue` | Skip to next iteration |
| `return` | Return value |
| `on error` | Error handling |

Insert a programming region via the **Programming** toolbar.

## Plotting

| Type | How |
|---|---|
| 2D X-Y plot | `Shift+2` or `@` |
| 3D surface plot | From Insert menu |
| Polar plot | From Insert menu |
| Contour plot | From Insert menu |

For X-Y plots: click the axis placeholders and type the variable or expression.

## Useful Tips

- **ORIGIN** — set to 0 or 1 to control array indexing start. Default is 0. Set with `ORIGIN := 1`.
- **TOL** — tolerance for numerical methods. Default ~10⁻³. Set with `TOL := 10⁻⁶`.
- **CTOL** — constraint tolerance for solve blocks.
- **Bold equals** (`Ctrl+=`) is the Boolean equality, used in solve blocks and conditions — different from `:=` (assign) and `=` (evaluate).
- Collapse/expand regions to organize long worksheets.
- Use text regions liberally to document your calculations.
- Right-click expressions for formatting and result options.

## File Types

| Extension | Description |
|---|---|
| `.mcdx` | Mathcad Prime worksheet |
| `.xmcd` | Mathcad 15 XML worksheet |
| `.mcd` | Legacy Mathcad worksheet |

---

*Applies to Mathcad Prime and Mathcad 15. Some shortcuts may vary between versions.*
