# VERILOG-SKILL-ASSESSMENT2
RAILWAY GATE AUTOMATION USING VERILOG HDL

1.	INTRODUCTION
Automatic railway gate systems enhance safety at railway crossings by minimizing human intervention and ensuring smooth train movement. Traditional manually operated gates often lead to delays, accidents, and miscommunication. This project focuses on designing a fully automated railway gate control mechanism using Verilog HDL. The system uses sensors to detect the approaching and departing trains and operates the gate motor and signals accordingly.

2.	OBJECTIVE
The main objectives of this project are:
•	To design a fully automated gate control system using Verilog HDL.
•	To detect train movement through entry and exit sensors.
•	To operate the gate motor (open/close) using an FSM controller.
•	To ensure safe road traffic flow through red and green signal lights.
•	To use sequential logic and timing control for realistic behavior.

3.	SYSTEM MODULES
The project consists of the following key modules:
•	Sensor Module – Detects train at entry and exit points.
•	FSM Controller – Controls gate movement and signal lights.
•	Motor Control – Drives gate up or down based on FSM output.
•	Signal Light Controller – Turns ON red or green light based on system state.
•	Timer Logic – Provides delays during gate opening and closing operations.

4.	WORKING PRINCIPLE
When a train is detected by the entry sensor, the FSM transitions from IDLE to APPROACH state. After a short delay, the gate begins closing. Once closed, the system enters the PASSING state and waits for the exit sensor to detect the train leaving the crossing. After detection and a predefined delay, the gate opens, and the system returns to the IDLE state. Signal lights guide vehicles during this entire process.

5.	FINITE STATE MACHINE (FSM)
The FSM consists of five states:
•	IDLE – Gate open, green light ON.
•	APPROACH – Train detected, delay before closing.
•	CLOSING – Motor drives gate downward.
•	PASSING – Train is passing, gate remains closed.
•	OPENING – Motor drives gate upward.

The FSM ensures synchronized control of motor, signals, and delays.

6.	ADVANTAGES
•	Reduced accidents at railway crossings.
•	No manual operation required.
•	Smooth gate operation due to FSM timing control.
•	Easily implementable on FPGA hardware.

#VERILOG CODE
````
module railway_gate(
    input  wire clk, rst,
    input  wire entry_sensor, exit_sensor,
    output reg motor_up, motor_down,
    output reg red_light, green_light
);

    // State encoding (pure Verilog)
    parameter IDLE=3'd0,
              APPROACH=3'd1,
              CLOSING=3'd2,
              PASSING=3'd3,
              OPENING=3'd4;

    reg [2:0] state, next;
    reg [31:0] cnt;

    // Sequential block
    always @(posedge clk) begin
        if (rst) begin
            state <= IDLE;
            cnt   <= 0;
        end else begin
            state <= next;

            if (state == APPROACH || state == CLOSING || state == OPENING)
                cnt <= cnt + 1;
            else
                cnt <= 0;
        end
    end

    // Combinational next-state logic
    always @(*) begin
        // default outputs
        motor_up   = 0;
        motor_down = 0;
        red_light  = 0;
        green_light = 0;
        next = state;

        case(state)

            IDLE: begin
                green_light = 1;
                if (entry_sensor) next = APPROACH;
            end

            APPROACH: begin
                red_light = 1;
                if (cnt > 10_000_000) next = CLOSING;
            end

            CLOSING: begin
                red_light = 1;
                motor_down = 1;
                if (cnt > 20_000_000) next = PASSING;
            end

            PASSING: begin
                red_light = 1;
                if (exit_sensor) next = OPENING;
            end

            OPENING: begin
                motor_up = 1;
                if (cnt > 20_000_000) next = IDLE;
            end

        endcase
    end
endmodule
````
#OUTPUT
<img width="899" height="518" alt="image" src="https://github.com/user-attachments/assets/08b112f5-0888-44e4-b935-5b08af697a84" />
<img width="899" height="518" alt="image" src="https://github.com/user-attachments/assets/5c185f44-8d60-48a1-885c-f5f16dac47ef" />
<img width="899" height="518" alt="image" src="https://github.com/user-attachments/assets/f3758f63-bb6d-48c3-8a95-8b2a54fbc04f" />
8.CONCLUSION
The automated railway gate system designed using Verilog HDL ensures improved safety and efficiency at railway crossings. With the integration of sensors, FSM logic, and motor control, the system provides reliable gate automation that can be deployed on FPGA hardware for real-world applications.

This project demonstrates the effective use of digital design principles, timing control, and HDL programming in developing a practical automation solution.
