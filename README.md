# SUPRI Gazebo Simulation with ArduSupri

Gazebo Harmonic simulation environment for SUPRI using ArduSub. This simulation only combine from reference and just modified the vehicle/model (/models/udin_rov) and ardusub. For the original repository, check the `master` branch.

This setup is intended to run on **WSL2/Ubuntu**. For other OS/environment, adjust by yourself (EMOT BATU 3 BIJI).
<img width="1513" height="772" alt="Screenshot 2026-06-07 223811" src="https://github.com/user-attachments/assets/2fcd4252-9255-402e-b50b-29e396bb0fec" />
<img width="278" height="227" alt="Screenshot 2026-06-20 170850" src="https://github.com/user-attachments/assets/7081917b-4fa4-4db6-9b2f-2588242a4183" />

## Requirements

- Windows 10/11
- WSL2
- Ubuntu 24.04
- Gazebo Harmonic
- ArduPilot
- Python 3
- CMake
- GCC/G++
- `ardupilot_gazebo`
- `ArduSupri`

## 1. Install WSL2 and Ubuntu

Install WSL2 and Ubuntu 24.04.

## 2. Clone ArduSub

Check this link: [Ardusupri](https://github.com/DEEP-UNDER-ROV/Ardusupri)

Clone the SUPRI ArduSub repository:

```bash
git clone https://github.com/DEEP-UNDER-ROV/Ardusupri.git
````

## 3. Clone and Build `ardupilot_gazebo`

The simulation requires the ArduPilot Gazebo plugin to connect Gazebo and SITL. Check this link: [ardupilot_gazebo](https://github.com/ArduPilot/ardupilot_gazebo/tree/main)

Clone the repository:

```bash
cd ~
git clone https://github.com/ArduPilot/ardupilot_gazebo.git
```

Create the build directory:

```bash
cd ~/ardupilot_gazebo
mkdir -p build
cd build
```

Configure:

```bash
cmake .. -DCMAKE_BUILD_TYPE=RelWithDebInfo
```

Build:

```bash
cmake --build . -j$(nproc)
```

A successful configuration should contain messages similar to:

```text
-- Compiling against Gazebo Harmonic
-- Found Protobuf: /usr/lib/x86_64-linux-gnu/libprotobuf.so
-- Configuring done
-- Generating done
```

## 4. Configure Environment Variables into Single `~/.bashrc`

Add the following configuration to `~/.bashrc`:

```bash
export GZ_VERSION=harmonic

export GZ_SIM_SYSTEM_PLUGIN_PATH=$HOME/ardupilot_gazebo/build:${GZ_SIM_SYSTEM_PLUGIN_PATH}

export GZ_SIM_RESOURCE_PATH=$HOME/ardupilot_gazebo/models:$HOME/ardupilot_gazebo/worlds:$HOME/supri_gz/models:$HOME/supri_gz/worlds:${GZ_SIM_RESOURCE_PATH}

export PATH=$PATH:$HOME/Ardusupri/Tools/autotest
```

Add the following aliases:

```bash
alias ireng_gz='cd ~/supri_gz/worlds && gz sim -v4 -r bluerov2_underwater.world'

alias ireng_sitl='cd ~/Ardusupri && source ~/Ardusupri/sitl_venv/bin/activate && python ~/Ardusupri/Tools/autotest/sim_vehicle.py -v ArduSub -f JSON -L RATBeach --out=udp:127.0.0.1:14550'
```

Add the following function to run the complete simulation:

```bash
ireng_sim() {
    echo "[SYSTEM] Starting Gazebo ROV world..."

    cd ~/supri_gz/worlds || return 1

    gz sim -v4 -r bluerov2_underwater.world &
    GZ_PID=$!

    echo "[SYSTEM] Waiting for Gazebo to stabilize..."
    sleep 8

    if ! kill -0 "$GZ_PID" 2>/dev/null; then
        echo "[ERROR] Gazebo crashed. Aborting simulation."
        return 1
    fi

    echo "[SYSTEM] Starting ArduSub SITL..."

    cd ~/Ardusupri/ArduSub || return 1
    source ~/Ardusupri/sitl_venv/bin/activate

    python ~/Ardusupri/Tools/autotest/sim_vehicle.py \
        -v ArduSub \
        -f JSON \
        -L RATBeach \
        --out=udp:127.0.0.1:14550
}
```

Add the following command to stop the simulation:

```bash
alias ireng_kill='killall -9 ardusub sim_vehicle.py mavproxy.py gz ruby xterm; echo "[SYSTEM] Simulation stopped successfully."'
```

Reload `.bashrc`:

```bash
source ~/.bashrc
```

## 5. Run Simulation

Run the complete Gazebo + ArduSub simulation:

```bash
ireng_sim
```

The simulation starts in the following order:

1. Gazebo Harmonic
2. Gazebo underwater world
3. ArduSub SITL
4. MAVLink connection through UDP port `14550`

## 6. Run Gazebo Only

To run Gazebo without SITL:

```bash
ireng_gz
```

## 7. Run SITL Only

To run ArduSub SITL without automatically starting Gazebo:

```bash
ireng_sitl
```

## 8. Stop Simulation

Stop the simulation using:

```bash
ireng_kill
```

> **Note:** `ireng_kill` terminates the processes used by the simulation. Avoid adding generic processes such as `python` or `python3` to the command because this may terminate unrelated Python processes.
