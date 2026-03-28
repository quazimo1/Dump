---
title: "My First Steps with FPGA and Verilog"
description: "Getting started with FPGA development – from blinking LEDs to understanding timing constraints."
pubDate: 2026-03-20
tags: ["fpga", "verilog", "embedded", "learning"]
draft: false
---

## Why FPGA?

As a graphics developer working on display drivers, I wanted to understand what happens on the other side of the hardware-software interface. FPGAs let you build custom digital circuits – including display controllers!

## Setup

- **Board**: Entry-level FPGA board
- **Toolchain**: Vendor-specific tools
- **Language**: Verilog (starting simple)

## First Project: Blink an LED

The "Hello World" of FPGA:

```verilog
module blinker (
    input clk,
    input rst,
    output reg led
);

    reg [31:0] counter;
    parameter MAX_COUNT = 32'd50000000; // 1 second at 50MHz
    
    always @(posedge clk or posedge rst) begin
        if (rst) begin
            counter <= 32'd0;
            led <= 1'b0;
        end else if (counter >= MAX_COUNT) begin
            counter <= 32'd0;
            led <= ~led;
        end else begin
            counter <= counter + 1'b1;
        end
    end
    
endmodule
```

## Lessons Learned

1. **Timing is everything** – Unlike software, everything happens in parallel
2. **Clock domains** – Need to think about synchronization
3. **Resources are finite** – LUTs, flip-flops, block RAM all count

## Next Steps

- Build a simple VGA controller
- Understand TMDS for DVI/HDMI
- Maybe implement a small framebuffer

---

*More FPGA posts coming as I learn!*
