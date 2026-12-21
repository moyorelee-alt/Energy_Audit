# Energy_Audit
Project: Event-Driven Energy-Audited Model
MATLAB Version used in creating codes: R2022a

1. What it does
Simulates ball-on-track impact excitation of a piezoelectric beam and compares
impulse, joined, and Hertz/Hunt-Crossley contact closures. Includes contact
calibration, energy-feasibility checks, multirate convergence tests, road and
traction excitation, and closure-power comparison.

2. How to run
Open MATLAB R2022a. Navigate to this folder. Type the script name and press Enter.
Run the scripts in order s01 to s06.

3. Run first
>> harvester_model.m

4. Main files
- harvester_models.m   : shared parameters, impact maps, contact modules
- TwoRateHarvester.m   : two-rate event-driven coordinator
- road_hub_accel.m     : road-profile and hub acceleration generation
- s01_calibration.m    : contact calibration and three-law comparison
- s02_energetic_bound.m: feasibility ceiling, load curve, and power envelope
- s03_multirate.m      : multirate convergence and energy-ledger checks
- s04_stochastic_geometric.m: road PSD and stochastic-integrator checks
- s05_power_compare.m  : closure-power comparison and energy histories on smooth road
- s06_combined_excitation.m  : road, traction, and combined-excitation cases
