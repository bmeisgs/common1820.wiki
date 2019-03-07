# Controlled devices

## Water pump

- dev.waterPump.getSpeed() -> float currentSpeedInM3perS
- dev.waterPump.getState() -> bool true:operating;false:stopped
- dev.waterPump.setSpeed(float newTargetSpeed) -> null
- dev.waterPump.setState(bool newState) -> null

## Gas intake valve

- dev.gasValve.getAperture() -> int 0(shut off)-100(completely open)
- dev.gasValve.setAperture(int newAperture) -> null

## Air intake fan

- dev.airFan.getRPM() -> int currentRPM
- dev.airFan.setRPM(int targetRPM) -> null, targetRPM between 0(turn off)-2000(max RPM)

## Spark igniter

- dev.sparkIgniter.ignite() -> null, produces one spark

# Additional sensors and inputs

## Thermostat input

- dev.thermostat.shouldOperate() -> bool true:shouldheat;false:shouldnotheat

## Water state

- dev.waterSensor.getPressure() -> float bars (pressure in bars, usually around 1.5-2.0)
- dev.waterSensor.getTemp() -> int degrees (in degrees celsius, like 55)

## Flame

- dev.flameSensor.getTemp() -> int degrees (in degrees celsius, like 800)

# Parameters

## User-set

- int tempTarget: target water temperature in deg celsius, default: 65

## Firmware-set (manufacturer-set)

NB: all range parameters mean relative range, so a setting of 5 means from target-5 to target+5.

- int waterTempRange: target water temperature range, default: 5
- int fanRange: fan rotation allowed range, default: 100
- int flameTempRange: flame temperature allowed range, default: 100
- float waterSpeedRange: water flow speed allowed range, default: 0.1
- int minFlameTemp: min flame temperature, below which the light is considered dead, default: 50
- int maxFlameTemp: max flame temperature, above which the system should shut down, default: 1900
- float minWaterPressure: min water pressure, below which a critical error should be sent, default: 0.9
- float maxWaterPressure: max water pressure, above which a critical error should be sent, default: 2.0
- int minFanRPM: min air intake fan rotation, below which the fan is considered stopped, default: 200
- int maxFanRPM: max air intake fan rotation, above which the fan is considered overworked, default: 2500
- int minGasValve: min gas intake valve percent, below which the gas is considered effectively shut off, default: 1
- int maxGasValve: max gas intake valve percent, above which the unit cannot be set, default: 100
- float minWaterFlowMS: min water flow speed in m3/s, below which the pump is deemed stopped, default: 0.001
- float maxWaterFlowMS: max water flow speed in m3/s, above which the pump is considered overrun, default: 0.02
- int maxIgniteAttempts: max ignition attempts, default: 5
- int ignitionTimeIntervalS: ignition gap time, default: 1
- int preIgnitionWaterCirculate: pre-ignition water circulation time in seconds, default: 3
- int preIgnitionFan: pre-ignition fan time in seconds, default: 2
- int postShutoffAirIntake: post-shutoff air intake fan operation time in seconds, default: 2
- int postShutoffCirculation: post-shutoff circulation time in seconds, default: 10

# System states and global values

- current: the current system component flags
  - current.heat: bool
  - current.ignite: bool
  - current.burn: bool
  - current.air: bool
  - current.water: bool
- target: the target (transition) system component flags
  - target.heat: bool
  - target.ignite: bool
  - target.burn: bool
  - target.air: bool
  - target.water: bool
- int errorState: if not 0, then an error number. If the system is in an error state, it cannot operate any longer and requires restart.
- int targetGasHeat: what temperature should the flame be in
- int targetWaterSpeed: what speed the water should circulate
