# Air-Traffic-control-simulation-
Air Traffic Control Simulation System is a real-time project that simulates aircraft movement in a controlled airspace. It tracks flights, detects collisions, and prioritizes emergency landings. Built using Python for visualization and C++ for logic, it demonstrates simulation and decision-making concepts.

## How to Add Manual Flights

You can manually add flights to the simulation using the input box in the UI. 
The format must be exactly three parts separated by spaces: **`[FlightID] [Fuel] [EmergencyStatus]`**

- **FlightID**: A unique name for the flight (e.g., `FL101`)
- **Fuel**: Fuel level (e.g., `10` for low, `80` for high)
- **EmergencyStatus**: `0` for Normal, `1` for Emergency

### Example Flights to Try:

You can copy and paste the following examples directly into the input box and click "**+ Add Flight**":

1. `DLH405 85 0` (Lufthansa flight, high fuel, normal)
2. `UAL12 15 1` (United Airlines, critical fuel, emergency landing)
3. `BAW76 40 0` (British Airways, medium fuel, normal)
4. `AFR303 90 0` (Air France, high fuel, normal)
5. `QFA11 5 1` (Qantas, practically empty, emergency)
6. `SIA25 55 0` (Singapore Airlines, medium fuel, normal)
7. `EZY88 30 0` (EasyJet, lower fuel, normal)
8. `JAL404 12 1` (Japan Airlines, critical fuel, emergency)
9. `RYR99 60 0` (Ryanair, good fuel, normal)
10. `THY101 45 0` (Turkish Airlines, medium fuel, normal)

When you add a manual flight, the Python UI will automatically pass these details to the C++ logic to determine the landing priority and assigned runway, which will be printed in the output console at the bottom of the window!
