# MINTS - system for machine motion planning and execution

This is the main repository for the SCF 2026 paper "Machine In The Stack: CNC Machine Motion Programming at Execution Time".

This is a work in progress :)

See paper webpage for more info >> https://em-yu.github.io/research/mints/

## Computer setup

More details about installation and usage can be found in the READMEs of individual repositories ([frontend](https://github.com/em-yu/mints-frontend/tree/main), [backend](https://github.com/em-yu/mints-backend/tree/main)).

The frontend and backend can be used independently of a CNC machine and Stepdance board by running the backend in `--no-machine` mode (useful to try out the system if you do not have access to a Stepdance board or CNC machine).

## Stepdance board and CNC machine setup

The Stepdance project has an independent [documentation website](https://stepdance.org/), please refer to it for more details.

To prepare a machine and Stepdance board for use with `MINTS`:
- Follow the [Getting Started Guide](https://stepdance.org/course/guides/00_preparation_and_resources) to be able to run Stepdance, with one caveat: currently, the version of the Stepdance Software Library that must be used is NOT the main one. Please use the appropriate branch/commit, that are linked in this repo's [embedded](embedded) directory. The easiest way to do so is to create the symbolic link (Step B) to point to the `embedded` subdirectory of wherever you cloned this repo.
- Prepare your CNC machine by making connectors for every stepper and servo motor, following the [guide for steppers](https://stepdance.org/docs/hardware/wiring_devices#wiring-stepper-motors) and [guide for servos](https://stepdance.org/docs/hardware/wiring_devices#wiring-servo-motor).
- Wire motors to Stepdance board, adding necessary drivers and [setting drivers currents](https://stepdance.org/docs/hardware/wiring_devices#setting-motor-driver-currents).
- Connect the Teensy on the Stepdance board to your computer through USB.
- Upload the sketch `embedded/lib/examples/python_connect_plugin/python_connect_plugin.io`
- Make sure no serial monitor is open on Arduino IDE, as it could prevent correct connection from the Python server.
- Note down the name of the port that the Teensy connects on.
- Now you are ready to run the backend server by passing in that port in the `--arduino-port` CLI argument.
- Note that depending on the machine's kinematics, and how the motors are wired, you may need to create a new kinematics description in `backend/configs`.


## Contact

Emilie Yu - emiliextyu@gmail.com