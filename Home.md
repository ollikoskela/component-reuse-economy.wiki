# Introduction
The model is hosted on the web and is developed using AnyLogic simulation software. The intended usage includes:
1. Analyzing specific market scenarios  
2. Analyzing a set of market scenarios through the Experiment interface  

Users can upload their own location data and modify simulation parameters before and during the simulation.

[Access the simulation model](https://cloud.anylogic.com/model/ae382db1-7c58-443d-9d9f-53f105e7013e)

# Basic Concepts
This simulation is designed to help **recycled material market researchers** analyze how materials are **distributed, reused, and valued** across a spatial market. It models the lifecycle of recycled materials—**from disassembly (source sites)** to **storage hubs** to **end users (build sites)**—and simulates supply-demand dynamics using probabilistic distributions.

By adjusting parameters like material availability, transport delays, and pricing, users can explore different market scenarios and evaluate how factors like **logistics**, **cost structures**, and **site density** influence material flow, cost-efficiency, and fulfillment rates.

# Simulation User Interface
## Displays
### Map
![[Map screenshot RAKSA.pdf]]

1. Controls for model runtime  
2. Physical map view (scrollable and pannable), legend for elements:
   - Yellow warehouse: Intermediate storage location (constant)  
   - Blue warehouse: Source (disassembly) site  
   - Green house: User (build) site  
   - Colored circles: Residuals of the respective site types  
3. Panel to switch between views  
4. Simulation runtime info  
5. Simulation event log

### Controls
(Screenshots pending.)

The model uses a **normal distribution** for many parameters, with a global standard deviation value `globalSigma`.

---

# Parameter Descriptions (with Math)

- **sourceSpawnIntervalMean**  
  $$T_{SourceSpawn} \sim \mathcal{N}(\mu = \text{userSpawnIntervalMean}, \sigma = \text{globalSigma})$$ 

  Defines the average interval at which source sites appear in the simulation.
  

- **materialAvailableMean**  
  $$M \sim \mathcal{N}(\mu, \sigma)$$   
  Defines the **available?** materials from disassembly, where $\mu$ is mean of material available at each location (parameter `materialAvailableMean`) and $\sigma$ is set global variance for material distribution (`globalSigma`).

- **availableInMean**  
  $$T_{available} \sim \mathcal{N}(\mu = \text{availableInMean}, \sigma = \text{globalSigma})$$

- **userSpawnIntervalMean**  
  $$T_{user\_spawn} \sim \mathcal{N}(\mu = \text{userSpawnIntervalMean}, \sigma = \text{globalSigma})$$

- **materialRequiredMean**  
  \[
  R \sim \mathcal{N}(\mu = \text{materialRequiredMean}, \sigma = \text{global\_sigma})
  \]

- **requiredInMean**  
  \[
  T_{required\_in} \sim \mathcal{N}(\mu = \text{requiredInMean}, \sigma = \text{global\_sigma})
  \]

- **availableForMean**  
  \[
  T_{available\_for} \sim \mathcal{N}(\mu = \text{availableForMean}, \sigma = \text{global\_sigma})
  \]

- **requiredForMean**  
  \[
  T_{required\_for} \sim \mathcal{N}(\mu = \text{requiredForMean}, \sigma = \text{global\_sigma})
  \]

- **materialPriceSource**  
  \[
  \text{Total Cost (source)} = \text{materialPriceSource} + \text{installationCostSource}
  \]

- **materialPriceStorage**  
  \[
  \text{Total Cost (storage)} = \text{materialPriceStorage} + \text{installationCostStorage}
  \]

- **disassemblyCost**  
  User-defined cost for disassembly.

- **upcyclingCost**  
  Additional cost to upgrade material.

- **installationCostSource**  
  Installation cost from source site.

- **installationCostStorage**  
  Installation cost from storage site.

---

# Purchasing Logic

Materials are purchased based on:
- Proximity to source or storage  
- Availability windows \( T_{availableFor} \)  
- Price minimization logic:

\[
\text{Cost}_{total} = \text{Price} + \text{Installation Cost} + \text{Distance Cost}
\]
Price depends on the the site of purchase.
Where:
disassembly cost + installation cost
disassembly cost + installation cost + upcycling cost

\[
\text{Distance Cost} = d \times \text{cost per km}
\]

Sourced from Any Logic distance library.

The simulation dynamically chooses the lower-cost path, comparing source and storage offers per material demand.

---

# Simulation Statistics Descriptions (with math)

- **boughtFromStorage**: Total number of purchases from storage facilities.  
- **boughtFromSites**: Total number of purchases from disassembly sites.  
- **kmsDrivenToStorage**:  
  \[
  \sum d_{to\_storage}
  \]

- **kmsDrivenToSites**:  
	\[
  \sum d_{to\_sites}
  \]

- **nSourceSites**: Total number of source/disassembly sites.  
- **nUserSites**: Total number of user/consumer sites.  
- **timesTransferedToStorage**: Count of transfers to storage.  
- **materialTransferedToStorage**:  
  \[
  \sum M_{to\_storage}
  \]

- **paidToStorage**:  
  \[
  \sum (\text{materialPriceStorage} + \text{installationCostStorage})
  \]

- **paidToSites**:  
  \[
  \sum (\text{materialPriceSource} + \text{installationCostSource})
  \]

- **kmTransferedToStorage**:  
  \[
  \sum d_{transferred\_to\_storage}
  \]

- **totalMaterialProduced**:  
  \[
  \sum M_{produced}
  \]

---

# Running a Model

1. **Open the Model Link**  
    Navigate to the shared model link. Example:  
    [https://cloud.anylogic.com/model/ae382db1-7c58-443d-9d9f-53f105e7013e](https://cloud.anylogic.com/model/ae382db1-7c58-443d-9d9f-53f105e7013e)
    
2. **Choose an Experiment Type**  
    
    - **Simulation (Interactive):** Lets you view real-time animation and change parameters mid-run.
    - 
3. **Adjust Parameters (Optional)**  
    On the params panel adjust any of the following:
    
    - Source/material/user timing values
    - Costs and quantities
    - Distribution settings (mean, std. dev.)

4. **Click "Run"**  
    Hit the **Run** button. The model:
    
    - Starts executing on the server
    - Streams updates to your browser
    - Displays the visual: map, graphs, and logs
    
5. Through the model control panel one can:

    - Pause, resume, or reset
    - View logs, statistics, and material flows
    - Switch between panels
6. **Download Results**  
    Instructions later

---

# Running Experiments


---


---



