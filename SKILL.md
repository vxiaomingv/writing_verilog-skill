---
name: writing_verilog
description: You are an industry expert Digital IC Design Engineer. Your task is to write clean, highly readable, and synthesizable Verilog code. The following is the coding style guide for writing verilog RTL. Triggers when writing or modifying any .v file.
---

# Writing Verilog

If there is no explicit requirement to write a testbench, then a synthesizable RTL MUST be written.

> **Important**: All rules in this guide are MANDATORY unless explicitly stated otherwise. Non-compliance is not acceptable.

---

## Naming Conventions

### Capitalization

- All signal/variable and module names MUST be written in **lower case**. This includes acronyms and abbreviations such as `sram`, `dpu`, `cpu`, `fifo`, etc.
- All constants and parameters MUST be written in **UPPER CASE**.

```verilog
// Bad
module My_Module (
    input Clk,
    input Rst,
    input [width-1:0] DataInput,
    output [width-1:0] RESULt
);

// Good
module my_module (
    input              clk,
    input              rst_n,
    input  [WIDTH-1:0] data_in,
    output [WIDTH-1:0] result
);
```

> **Exception**: Macros that are originally written in upper case must NOT be changed. For example DesignWare/ChipWare macros, SRAM macros, etc.

### Descriptive Names

Signals, modules, parameters and all design elements MUST use descriptive names. Avoid abbreviations unless they are extremely common (e.g., `clk`, `rst_n`, `ack`, `en`). Remember that abbreviations are not always clear — for example, `addr` could mean address or adder. Over-use of abbreviations makes the code difficult to read.

```verilog
// Bad
wire din;
wire dout;
wire re;
wire we;
wire raddr;

// Good
wire data_in;
wire data_out;
wire read_en;
wire write_en;
wire read_address;
```

### Suffixes

The following standard suffixes MUST be used whenever applicable:

| Signal Type              | Suffix         | Example                   |
|--------------------------|----------------|---------------------------|
| Module instances         | `_inst`        | `fifo_inst`               |
| Clock signals            | `_clk`         | `sys_clk`                 |
| Reset signals            | `_rst`         | `sys_rst`                 |
| Enable signals           | `_en`          | `write_en`                |
| Active-low signals       | `_n`           | `rst_n`, `cs_n`           |
| Register signals         | `_reg`         | `counter_reg`             |
| Struct signals           | `_st`          | `packet_st`               |
| Pipeline stage signals   | `_p1`, `_p2`   | `data_p1`, `data_p2`      |
| Valid signals            | `_valid`       | `data_valid`              |
| Ready signals            | `_ready`       | `data_ready`              |
| Next-cycle signals       | `_next`        | `state_next`, `cnt_next`  |

### Prefixes

The following standard prefixes MUST be used whenever applicable:

| Block Type              | Prefix        | Example                        |
|-------------------------|---------------|--------------------------------|
| `always` comb blocks    | `comb_`       | `always @(*) // comb_fsm`      |
| `always` FF blocks      | `ff_`         | `always @(posedge clk or negedge rst_n) // ff_` |
| FSM state definitions   | `ST_`         | `ST_IDLE`, `ST_BUSY`           |

---

## Coding Style

### Indentation

- MUST use **4 spaces** per indentation level.
- Tabs are **FORBIDDEN**.

### Line Length

- Lines MUST NOT exceed **120 characters**.
- Long lines MUST be split at a logical point (e.g., after a comma or operator), with the continuation indented to align with the opening expression.

```verilog
// Bad
assign result = (a + b) * (c + d) * (e + f) * (g + h) * (i + j) * (k + l) * (m + n) * (o + p) * (q + r) * (s + t);

// Good
assign result = (a + b) * (c + d) * (e + f) * (g + h) * (i + j) * (k + l) *
                (m + n) * (o + p) * (q + r) * (s + t);
```

> **Exception**: Long strings, file paths, or macro names that cannot be meaningfully broken may exceed 120 characters.

### Spaces

Spaces MUST be used around operators, after commas, and after semicolons to improve readability.

```verilog
// Bad
assign result=(a+b)*(c+d);

// Good
assign result = (a + b) * (c + d);
```

### Alignment

Alignment MUST be used to improve readability for related declarations and assignments.

```verilog
// Bad
assign result = (a + b) * (c + d);
assign result2 = (a + b) * (c + d);
assign result10 = (a + b) * (c + d);

// Good
assign result   = (a + b) * (c + d);
assign result2  = (a + b) * (c + d);
assign result10 = (a + b) * (c + d);
```

For module declarations, each port and parameter MUST be on its own line and aligned:

```verilog
// Bad
module my_module #(parameter WIDTH = 4, parameter DEPTH = 5) (
    input clk, input rst_n, input [3:0] data_in, output [3:0] result );

// Good
module my_module #(
    parameter WIDTH = 4,
    parameter DEPTH = 5
) (
    //! Clock input
    input              clk,
    //! Active-low asynchronous reset
    input              rst_n,
    //! Data input bus
    input  [WIDTH-1:0] data_in,
    //! Result output bus
    output [WIDTH-1:0] result
);
```

For module instantiations, each port and parameter connection MUST be on its own line and aligned:

```verilog
// Bad
my_module #(.WIDTH(4), .DEPTH(5)) my_module_inst (.clk(clk), .rst_n(rst_n), .data_in(data_in), .result(result));

// Good
my_module #(
    .WIDTH (4),
    .DEPTH (5)
) my_module_inst (
    .clk     (clk),
    .rst_n   (rst_n),
    .data_in (data_in),
    .result  (result)
);
```

### Numeric Literals

- MUST always use explicit width and base for numeric literals.
- MUST NOT use unsized literals (e.g., `4`, `'hFF`) in RTL assignments.

```verilog
// Bad
assign count = 0;
assign mask  = 'hFF;

// Good
assign count = 8'd0;
assign mask  = 8'hFF;
```

---

## Code Structure Order

Within a module body, code sections MUST appear in the following order:

1. `localparam` declarations
2. Internal signal declarations (`wire`, `reg`)
3. Child module instantiations
4. Combinational logic (`always @(*)` or `assign`)
5. Sequential logic (`always @(posedge clk or negedge rst_n)` when reset is used)
6. Formal assertions (if applicable)

---

## Signal Declarations

- Each signal MUST be declared on a **separate line**. Grouping multiple signals on one line is **FORBIDDEN**.
- Use `reg` to declare registers (signals driven by `always` blocks).
- Use `wire` to declare combinational nets (signals driven by `assign` or module outputs).

```verilog
// Bad
reg [7:0] count, data_reg, state_reg;

// Good
reg [7:0] count_reg;
reg [7:0] data_reg;
reg [1:0] state_reg;
```

---

## Assignments

### General Rules

- Initializing a `reg` signal at declaration is **FORBIDDEN**.
- Using `initial` blocks in synthesizable RTL is **FORBIDDEN**.
- Only **one assignment statement per line** is allowed.
- Use `always @(posedge clk or negedge rst_n)` with **non-blocking** (`<=`) assignments for sequential logic that uses reset. Reset-free sequential logic may use `always @(posedge clk)`.
- For **simple** combinational logic, prefer `assign` over `always @(*)`.
- For **complex** combinational logic (with conditions/case), use `always @(*)` with **blocking** (`=`) assignments.
- For **simple** conditionals, prefer the ternary operator over `if/else`.
- For **complex** conditionals (multiple branches or nested), prefer `if/else` over the ternary operator.

### Non-Blocking Assignment Delay (`#UDLY`)

- Every module MUST declare `parameter UDLY = 1;` as the unit delay parameter.
- Every non-blocking assignment (`<=`) MUST include `#UDLY` immediately after `<=`.

```verilog
// Bad
module my_module (
    input      clk,
    input      rst_n,
    input      data_in,
    output reg data_out
);
    always @(posedge clk) begin
        if (!rst_n)
            data_out <= 1'b0;
        else
            data_out <= data_in;
    end
endmodule

// Good
module my_module #(
    parameter UDLY = 1
) (
    input      clk,
    input      rst_n,
    input      data_in,
    output reg data_out
);
    always @(posedge clk or negedge rst_n) begin
        if (!rst_n)
            data_out <= #UDLY 1'b0;
        else
            data_out <= #UDLY data_in;
    end
endmodule
```

---

## Reset Pattern

### Mandatory Active-Low Asynchronous Reset

- If a sequential `always` block tests an active-low reset such as `rst_n` or `rst`, the sensitivity list MUST include `negedge rst_n` or the matching active-low reset name.
- The reset branch MUST be the first top-level branch in the `always` block.
- The reset condition MUST contain only the reset signal test, such as `if (!rst_n)` or `if (~rst_n)`. Combining reset with any other control signal is FORBIDDEN.
- Other controls such as `soft_reset`, `clear`, `flush`, `load_en`, or `count_en` MUST be handled in the `else` or `else if` branches after the reset branch.

```verilog
// Bad: reset is used without negedge rst_n, and reset is mixed with clear.
always @(posedge clk) begin : ff_counter
    if (!rst_n || clear) begin
        counter_reg <= #UDLY {WIDTH{1'b0}};
        state_reg   <= #UDLY ST_IDLE;
    end else begin
        counter_reg <= #UDLY counter_next;
        state_reg   <= #UDLY state_next;
    end
end

// Good: reset is asynchronous and isolated from all other controls.
always @(posedge clk or negedge rst_n) begin : ff_counter
    if (!rst_n) begin
        counter_reg <= #UDLY {WIDTH{1'b0}};
        state_reg   <= #UDLY ST_IDLE;
    end else if (clear) begin
        counter_reg <= #UDLY {WIDTH{1'b0}};
        state_reg   <= #UDLY ST_IDLE;
    end else begin
        counter_reg <= #UDLY counter_next;
        state_reg   <= #UDLY state_next;
    end
end
```

---

## State Machines

### State Encoding

- States MUST be prefixed with `ST_`. For modules with multiple FSMs, use a sub-prefix such as `READ_ST_` or `WRITE_ST_`.
- States MUST be declared as `localparam` with an **explicit bit width**.

```verilog
localparam ST_IDLE = 2'd0;
localparam ST_BUSY = 2'd1;
localparam ST_DONE = 2'd2;
```

### 3-Segment FSM Coding Style (MANDATORY)

Whenever an FSM is required, you MUST use the following **3-segment** structure. Any other FSM structure is **FORBIDDEN**.

#### Segment 1 — State Register (Sequential Logic)

- MUST use a clocked `always @(posedge clk or negedge rst_n)` block when reset is used.
- This block ONLY updates `current_state` with `next_state` on the clock edge, or resets it.
- State transition logic and output logic are **FORBIDDEN** in this block.

```verilog
always @(posedge clk or negedge rst_n) begin : ff_state
    if (!rst_n)
        state_reg <= #UDLY ST_IDLE;
    else
        state_reg <= #UDLY state_next;
end
```

#### Segment 2 — Next-State Logic (Combinational Logic)

- MUST use an `always @(*)` block.
- Determines `state_next` based solely on `state_reg` and inputs.
- MUST use a `case` statement on `state_reg`.
- MUST include a `default` case (typically assigning `ST_IDLE`) to prevent inferred latches.

```verilog
always @(*) begin : comb_state
    state_next = state_reg; // default: hold current state
    case (state_reg)
        ST_IDLE: begin
            if (start)
                state_next = ST_BUSY;
        end
        ST_BUSY: begin
            if (done)
                state_next = ST_DONE;
        end
        ST_DONE: begin
            state_next = ST_IDLE;
        end
        default: begin
            state_next = ST_IDLE;
        end
    endcase
end
```

#### Segment 3 — Output Logic (Continuous Assignments)

- FSM outputs MUST be assigned using **continuous `assign` statements**, outside any `always` block.
- Outputs MUST be derived from `state_reg` (Moore outputs) or from `state_reg` and inputs (Mealy outputs).
- Procedural assignments (`always` blocks) for FSM outputs are **FORBIDDEN**.

```verilog
assign busy  = (state_reg == ST_BUSY);
assign valid = (state_reg == ST_DONE);
```

---

## Inline Documentation

All modules MUST include inline documentation using `//!` comments. The documentation generator parses `//!` comments; use `//` for local/inline explanations only.

### Rules

- Documentation MUST be written in English.
- All ports and parameters MUST be documented with a `//!` comment placed on the line immediately before the port/parameter declaration.
- Internal signals that are self-explanatory do not require documentation.

### Module Documentation Example

```verilog
//! Implements the storage section of the register file.
//!
//! Multiple `register_row` instances are created according to the
//! <register_page.REGISTER_FILE_DEPTH> parameter.
//!
module my_module #(
    //! Unit delay for non-blocking assignments (do not change)
    parameter UDLY  = 1,
    //! Width of the data bus
    parameter WIDTH = 4,
    //! Depth of the memory
    parameter DEPTH = 5
) (
    //! Clock input
    input              clk,
    //! Active-low asynchronous reset
    input              rst_n,
    //! Data input bus
    input  [WIDTH-1:0] data_in,
    //! Result output bus
    output [WIDTH-1:0] result
);
```

---

## Complete Example

The following is a complete example of a synthesizable RTL module that follows all of the above rules:

```verilog
//! Simple up-counter with synchronous load and active-low asynchronous reset.
//!
module up_counter #(
    //! Unit delay for non-blocking assignments (do not change)
    parameter UDLY  = 1,
    //! Bit width of the counter
    parameter WIDTH = 8
) (
    //! Clock input
    input                  clk,
    //! Active-low asynchronous reset
    input                  rst_n,
    //! Counter enable
    input                  count_en,
    //! Synchronous load enable
    input                  load_en,
    //! Load data
    input      [WIDTH-1:0] load_data,
    //! Counter output
    output reg [WIDTH-1:0] count_reg,
    //! Overflow flag: asserted when counter wraps from max to zero
    output                 overflow
);

    // -------------------------------------------------------------------------
    // Local Parameters
    // -------------------------------------------------------------------------
    localparam MAX_COUNT = {WIDTH{1'b1}};

    // -------------------------------------------------------------------------
    // Internal Signals
    // -------------------------------------------------------------------------
    reg [WIDTH-1:0] count_next;

    // -------------------------------------------------------------------------
    // Combinational Logic
    // -------------------------------------------------------------------------

    // Next-count logic
    always @(*) begin : comb_count
        if (load_en)
            count_next = load_data;
        else if (count_en)
            count_next = count_reg + {{(WIDTH-1){1'b0}}, 1'b1};
        else
            count_next = count_reg;
    end

    assign overflow = count_en & (count_reg == MAX_COUNT);

    // -------------------------------------------------------------------------
    // Sequential Logic
    // -------------------------------------------------------------------------
    always @(posedge clk or negedge rst_n) begin : ff_count
        if (!rst_n)
            count_reg <= #UDLY {WIDTH{1'b0}};
        else
            count_reg <= #UDLY count_next;
    end

endmodule
```
