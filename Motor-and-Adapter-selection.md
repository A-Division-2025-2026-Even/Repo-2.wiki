# Motor Selection Calculation

## Material Used
Foam Board

## Density of Material

Density = 1 g/cm³

## Total Volume of the Maze

Volume = 3 cm × 30 cm × 30 cm

Volume = 2700 cm³

## Mass Calculation

Mass = Density × Volume

Mass = 1 × 2700

Mass = 2700 g

Mass = 2.700 kg

## Force Calculation

F = m × g

F = 2.7 × 9.81

F = 26.487 N

## Torque Calculation

r = 0.06 m

Torque = (F × r) / 9.81

Torque = (26.487 × 0.06) / 9.81

Torque = 1.58922 / 9.81

Torque = 0.162 kg·m

Torque = 1.62 kg·cm

## Total Torque

Total Torque = 1.62 kg·cm

## Applying Safety Factor

Safety Factor = 1.5

Required Torque = 1.62 × 1.5

Required Torque = 2.43 kg·cm

## Suitable Motor

**MG995 Servo Motor**

- Rated Torque = 9.4 kg·cm at 4.8 V
- Required Torque = 2.43 kg·cm

Since the rated torque of the MG995 servo motor is greater than the required torque, the motor is suitable for operating the maze tilting mechanism.


# Adapter Selection

## Servo Motor Used

**MG995 Servo Motor**

### Rated Voltage

Rated Voltage = 4.8 V – 6 V

### Rated Current

Rated Current = 1 A

### Current Requirement for Two Motors

Since two servo motors are connected in parallel, the total current drawn is:

Total Current = Current per Motor × Number of Motors

Total Current = 1 A × 2

Total Current = 2 A

### Adapter Selection

The power supply should provide:

- Output Voltage = 5 V
- Output Current = 2 A

### Selected Adapter

**5 V, 2 A Power Adapter**

The selected adapter satisfies the voltage and current requirements of both MG995 servo motors and is suitable for powering the system.