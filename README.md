# 4-bit-multiplier-using-Verilog
## Reg No: 212226370005
## Name: SATHANA K
## EXPT. NO. :5 DESIGN A 4-BIT MULTIPLIER USING VERILOG
## Aim:
To design, implement, and simulate a 4-bit multiplier using Verilog HDL
and verify its functionality through simulation in Xilinx Vivado.
## Requirement:
1. System Verilog-supported software (ModelSim or Xilinx Vivado)
2. Computer system with a supported operating system (Windows/Linux/Mac)
## Verilog Code:
a. Multiplier Design
```
(multiplier.v) module multiplier (
input [3:0] A, // 4-bit Multiplicand
input [3:0] B, // 4-bit Multiplier
 output [7:0] P // 8-bit Product
);
 assign P = A * B; // Direct multiplication operation endmodule
```
b. Testbench (multiplier_tb.v)
```
module multiplier_tb; reg [3:0]
A, B;
 wire [7:0] P;
 // Instantiate the multiplier module
multiplier uut (
 .A(A),
 .B(B),
 .P(P)
 );
 initial begin
 // Apply Test Cases
 A = 4'b0000; B = 4'b0000; // 0 x 0
 #10 A = 4'b0011; B = 4'b0101; // 3 x 5
 #10 A = 4'b1111; B = 4'b1111; // 15 x 15
 #10 A = 4'b1010; B = 4'b1001; // 10 x 9
 #10 A = 4'b1100; B = 4'b0011; // 12 x 3
 #10 $stop;
end
 initial begin
 $monitor("Time=%0t | A=%b | B=%b | P=%b", $time, A, B, P);
end
endmodule
```
## Procedure:
1. Create a New Project:
• Open Xilinx Vivado and click Create New Project.
• Select RTL Project and name the project (e.g., Multiplier_Project).
• Choose the appropriate FPGA board and settings.
2. Add Source Files:
• Add multiplier.v as the design source.
• Add multiplier_tb.v as the simulation source.
3. Synthesis and Implementation:
• Click on Run Synthesis to ensure there are no syntax errors.
• Proceed to Implementation and resolve any warnings if needed.
4. Simulation:
• In the Flow Navigator, click Run Simulation > Run Behavioral Simulation.
• Right-click in the waveform window and select Add All Signals to
Waveform.
• Adjust the simulation time and observe the output in the waveform window.
5. View and Export Waveform:
• Use the Zoom and Fit to Screen options to clearly view the waveform.
• Export the waveform by selecting File > Export > Waveform and save it as
.png or .pdf.
## Output:
<img width="854" height="480" alt="image" src="https://github.com/user-attachments/assets/ce0a7279-ab99-4f1c-a749-3a0a268a1e94" />

## Conclusion:
• A 4-bit binary multiplier was successfully designed and simulated using
Verilog HDL.
• The simulation confirmed the correct multiplication of binary numbers with
results displayed in an 8-bit output.
• This multiplier design is efficient and can be expanded to handle larger
bitwidths.

