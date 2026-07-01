# Router1X3

A Verilog HDL implementation of a 1x3 Packet Router.

## Project Description

This project implements a 1x3 Router that routes incoming packets to one of three output FIFOs based on the destination address contained in the packet header.

The design is written in Verilog HDL and verified using ModelSim.

## Modules

### RTL Modules

- router_fifo.v
- router_fsm.v
- router_reg.v
- router_sync.v
- router_top.v

### Testbenches

- router_fifo_tb.v
- router_fsm_tb.v
- router_reg_tb.v
- router_sync_tb.v
- router_top_tb.v

## Features

- 1 Input Port
- 3 Output Ports
- Packet Routing
- FIFO Based Buffering
- FSM Controlled Operation
- Synchronization Logic
- Soft Reset Support

## Tools Used

- Verilog HDL
- ModelSim
- Visual Studio Code
- Git
- GitHub

## Author

Siva P

GitHub: https://github.com/psiva-dvee