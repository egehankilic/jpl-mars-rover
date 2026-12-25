# Mars Rover (ROS 2): sensor code generated from a model

Team project at FH Aachen, 2025/26. The rover follows NASA JPL's
[Open Source Rover](https://github.com/nasa-jpl/open-source-rover) and runs ROS 2 Humble
on a Raspberry Pi. Our question: can sensor code be generated from a model and still run
on the rover's software?

## What we did

- Modelled an ultrasonic sensor in AutoFOCUS 3 and generated C code from it
- Wrapped generated C code in ROS 2 nodes, see `src/osr-rover-code/ROS/ultrasonic_sensor`
- Simulated the rover in Gazebo and RViz
- Tested plugins and adapters on Windows, macOS and Ubuntu, and wrote down what failed

## What came out

- A status-light node around generated code builds with colcon, shows up in the ROS graph
  and reacts to published messages
  ([results, German](project-documentation/06-manueller_ansatz/07_fazit_und_ergebnisse.md))
- One adapter didn't match our ROS 2 version, and exporting only worked for top-level
  components ([limits, German](project-documentation/01-ueberblick/umfang-und-abgrenzung.md))

## Team and credits

Abdulrahman Omar Saeed Al-Qathmi, Ahmet Taha Topal, Egehan Kilic and Enis Cobanoglu.
Who did what: [team page, German](project-documentation/01-ueberblick/team-und-rollen.md).
All commits here carry one author name, but the work is the team's.

The code in `src/osr-rover-code` builds on
[nasa-jpl/osr-rover-code](https://github.com/nasa-jpl/osr-rover-code) (Apache 2.0) and on
the work of an earlier student group.

## Run the simulation

Ubuntu 22.04 with ROS 2 Humble. Build inside `src/osr-rover-code/ROS/osr_gazebo`:

    colcon build --symlink-install
    source install/setup.bash
    ros2 launch osr_gazebo empty_world.launch.py

The manual for the real rover is in [docs/betrieb.md](docs/betrieb.md) (German).
