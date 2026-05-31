

# Verilog HDL Design and Verification of SR, JK, T, and D Flip-Flops

## Aim

To design, simulate, and verify the operation of SR, JK, T, and D Flip-Flops using Verilog HDL.

## Apparatus Required
Computer/Laptop
Verilog HDL Simulator (ModelSim/Vivado/Quartus Prime/JDoodle)
Verilog HDL Software
Windows/Linux Operating System
## Theory

A Flip-Flop is a bistable sequential circuit capable of storing one bit of information. It changes state according to the input signals and clock pulse.

SR Flip-Flop

The Set-Reset (SR) Flip-Flop has two inputs, S and R.

S=0, R=0 → No Change
S=0, R=1 → Reset
S=1, R=0 → Set
S=1, R=1 → Invalid State
JK Flip-Flop

The JK Flip-Flop eliminates the invalid state of the SR Flip-Flop.

J=0, K=0 → No Change
J=0, K=1 → Reset
J=1, K=0 → Set
J=1, K=1 → Toggle
T Flip-Flop

The T Flip-Flop toggles its output whenever T=1.

T=0 → No Change
T=1 → Toggle
D Flip-Flop

The D Flip-Flop transfers the input D to output Q on the active clock edge.

Q = D
## Program
```
module flipflops;

reg S,R,J,K,T,D,clk;
reg Q_SR,Q_JK,Q_T,Q_D;

initial
begin
    clk = 0;
    forever #5 clk = ~clk;
end

// SR Flip-Flop
always @(posedge clk)
begin
    case({S,R})
        2'b00: Q_SR <= Q_SR;
        2'b01: Q_SR <= 0;
        2'b10: Q_SR <= 1;
        2'b11: Q_SR <= 1'bx;
    endcase
end

// JK Flip-Flop
always @(posedge clk)
begin
    case({J,K})
        2'b00: Q_JK <= Q_JK;
        2'b01: Q_JK <= 0;
        2'b10: Q_JK <= 1;
        2'b11: Q_JK <= ~Q_JK;
    endcase
end

// T Flip-Flop
always @(posedge clk)
begin
    if(T)
        Q_T <= ~Q_T;
end

// D Flip-Flop
always @(posedge clk)
begin
    Q_D <= D;
end

initial
begin

Q_SR=0;
Q_JK=0;
Q_T=0;
Q_D=0;

S=1; R=0;
J=1; K=0;
T=1;
D=1;

#10;

$display("SR Flip-Flop : Q = %b",Q_SR);
$display("JK Flip-Flop : Q = %b",Q_JK);
$display("T Flip-Flop  : Q = %b",Q_T);
$display("D Flip-Flop  : Q = %b",Q_D);

#10;
$finish;

end

endmodule
```
## Output
<img width="409" height="218" alt="image" src="https://github.com/user-attachments/assets/76e26209-51da-45ef-8815-3e60a22579c8" />

## Result

Thus, the SR, JK, T, and D Flip-Flops were designed, simulated, and verified successfully using Verilog HDL. The obtained outputs were found to be correct.
