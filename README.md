## Exploring National Flood Insurance Program (NFIP) Flood Zones

**[View the full analysis →](https://atwooddc.github.io/nfip-flood-analysis/)**

FEMA uses flood zones to define regions of varying exposure to flood risk. Historically, they were the main factor in pricing NFIP policies. This project explores how fundamental insurance statistics of the NFIP vary between flood zones.

### Motivation

Flood risk has been a part of everywhere I've lived. 
Growing up in the Pacific Northwest, I saw "Tsunami Evacuation Route" signs all over the coast.
Now in Brooklyn, seasonal nor'easters and hurricanes prompt days-long flood warnings. 
My first experience analyzing flooding was a final project for a Modeling and Simulation college course. 
My team built an agent-based model of a tsunami evacuation in NetLogo using inundation data from NOAA's MOST (Method of Splitting Tsunami) model. 

As part of my move to P&C actuarial work, I wanted to look at flooding from the insurance side, and the NFIP caught my eye.
Its mission is admirable, but it has been in the headlines since 2005 for its billions of dollars in debt, a sign that premiums haven't kept up with losses. 
For decades, those premiums were set mainly by flood zone, and zones have long been criticized as too crude to capture a single property's risk.
With Risk Rating 2.0 moving pricing away from zones, I set out to see what claims and policy data say about how well zones separated risk.
The NFIP's public data also gave me a real, messy portfolio to practice the fundamentals of ratemaking on: choosing an exposure base, calculating frequency, severity and pure premium, and comparing loss ratios across groups.

### Summary of Findings

The analysis runs from 2010 through 2025.

- No exposure base was proportional to losses across building sizes. I used insured amount.
- Loss ratio was not consistent across zones. From 2010 to 2025, the loss ratio before expenses was 99.6% for A zones, 81.3% for moderate/minimal zones, and 49.1% for V zones.
- Coastal V zones paid the highest premium per dollar insured, for both condo and non-condo buildings.
- A zones, rather than V zones, had the highest claim frequency and pure premium per dollar insured.
- Each zone experienced its highest loss ratio in a year with a different major hurricane. The highest was 575%, in moderate/minimal zones in 2017 (Harvey, among others).
- Under Risk Rating 2.0, average premium per $100 insured fell 37% in V zones, stayed level in A zones, and rose 33% in moderate/minimal zones.

### Instructions for Running the Project

The notebook uses two datasets from [OpenFEMA](https://www.fema.gov/about/openfema/data-sets). They are too large to store on GitHub, so they need to be downloaded separately.

You'll need Python 3.10 or newer and about 4 GB of free disk space for the data.

1. **Clone the repository.**

   ```bash
   git clone https://github.com/atwooddc/nfip-flood-analysis.git
   cd nfip-flood-analysis
   ```

2. **Create a virtual environment and install the packages.**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate        # on Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

   You'll also need a way to open Jupyter notebooks, such as JupyterLab (`pip install jupyterlab`) or VS Code.

3. **Download the data.** From each FEMA page below, download the full dataset as a Parquet file:

   - [Redacted Claims (v3)](https://www.fema.gov/openfema-data-page/nfip-redacted-claims-v3), about 160 MB
   - [Redacted Policies (v3)](https://www.fema.gov/openfema-data-page/nfip-redacted-policies-v3), about 3.7 GB

   Create a `data/raw/` folder at the top of the project and save the two files in it with these names:

   ```
   nfip-flood-analysis/
   ├── data/
   │   └── raw/
   │       ├── NfipClaimsV3.parquet
   │       └── NfipPoliciesV3.parquet
   └── notebooks/
       └── flood_zone_analysis.ipynb
   ```

4. **Run the notebook.** Open `notebooks/flood_zone_analysis.ipynb` and run all cells from the top.

   On the first run, the notebook downloads the Consumer Price Index from [FRED](https://fred.stlouisfed.org/series/CPIAUCNS) and saves it as `data/raw/cpi_u.csv`, so it needs an internet connection. If that download fails, download the CSV from the FRED page yourself and save it under the same name.

**Notes**

- The policy data has about 75 million records. Most cells run quickly, but the cell that calculates time-weighted exposure is the slowest and may take a few minutes.
- FEMA updates these datasets regularly, so a newer download will produce slightly different numbers. The results shown in the notebook come from files downloaded on November 4, 2026.
