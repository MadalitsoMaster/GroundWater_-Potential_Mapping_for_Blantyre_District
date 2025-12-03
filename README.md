# Groundwater Potential Mapping for Blantyre District, Malawi

This project develops a detailed groundwater potential assessment for Blantyre District using
GIS, remote sensing, and multi-criteria spatial analysis (MCA). The analysis integrates terrain,
surface hydrological features, geology, land use, and rainfall to produce both **continuous**
(0–1 index) and **classified** (Very Low to Very High) groundwater potential maps.

These outputs provide actionable insights for water supply planning, WASH interventions, climate
resilience, and sustainable groundwater management in Malawi.

---

## Why This Analysis Is Important

Groundwater is Malawi’s most reliable and climate-resilient water source, especially in districts
experiencing:

- Highly variable rainfall  
- Frequent droughts  
- Declining surface water availability  
- Increased demand for safe water supply  

This analysis identifies areas with **high groundwater potential**—critical for planning boreholes,
monitoring recharge zones, prioritizing WASH investments, and supporting long-term water security.

It also highlights **low-potential zones**, helping reduce failed boreholes and saving costs for
government agencies and development partners.

---

## Organizations That Can Use This Analysis (and Their Applications)

### 1. **Government Agencies**
#### **Ministry of Water & Sanitation**
- Borehole siting
- Identification of sustainable aquifer zones
- Long-term groundwater resource planning

#### **Malawi Water Resources Authority (NWRA)**
- Groundwater licensing
- Monitoring and protection of recharge zones
- Catchment-level hydrological analysis

#### **Blantyre Water Board (BWB)**
- Groundwater-based backup systems
- Planning small rural water systems in peri-urban areas
- Reducing pressure on surface water and Shire River systems

#### **DCCMS (Department of Climate Change & Meteorological Services)**
- Linking rainfall variability with groundwater recharge
- Climate resilience assessments

#### **DoDMA (Department of Disaster Management Affairs)**
- Identifying drought-resilient water sources during emergencies
- Supporting humanitarian response planning

---

### 2. **International NGOs (WASH, DRR, Climate Programs)**

#### **World Vision Malawi**
- Borehole drilling program planning  
- Reducing failure rates through hydrogeological suitability mapping  
- Supporting community WASH interventions  

#### **WaterAid**
- Improving water access planning  
- Prioritizing high-yield aquifer zones for rural supply  

#### **UNICEF Malawi WASH Program**
- Safe water point mapping  
- Strategic siting for school and health-facility boreholes  

#### **CARE, CRS, Save the Children**
- DRR and resilience-focused WASH programs  
- Emergency water supply planning  

#### **Red Cross Malawi**
- Emergency groundwater assessments during drought/flood events  

---

### 3. **Donor Agencies & Development Partners**

#### **UNDP, GEF, World Bank, African Development Bank**
- Climate adaptation investment planning  
- Catchment management projects  
- Funding prioritization based on hydrogeological evidence  

#### **USAID (MERIT, DISCOVER, Titukulane, etc.)**
- Community resilience to drought  
- Evidence-based water investment planning  

---

### 4. **Private Sector & Consulting Firms**
#### **Hydrogeology & Drilling Companies**
- Improving borehole success rates  
- Reducing exploratory drilling costs  
- Targeting high-yield zones  

#### **Environmental & Engineering Firms (SMEC, GITEC, NIRAS, etc.)**
- Supporting ESIAs  
- Integrating groundwater modelling into project design  

---

### 5. **Academic & Research Institutions**
- Hydrogeology training  
- Remote sensing modelling  
- Sustainability and water resources research  

---

## Key Outputs

### **1. Continuous Groundwater Potential Map**
- Value range: **0 (Very Low) – 1 (Very High)**
- Indicates gradients of groundwater recharge and storage potential.
- Useful for advanced hydrological modelling.

### **2. Classified Groundwater Potential Map**
Classes:
- Very High  
- High  
- Medium  
- Low  
- Very Low  

This map is ideal for:
- Stakeholder communication  
- Planning meetings  
- Field operations  
- Proposal writing for donors  

Visuals are uploaded 

---

## Method Summary

### Factors Integrated:
1. Slope  
2. Drainage Density  
3. Geology  
4. Land Use/Land Cover  
5. Rainfall  

Each factor was reclassified, normalized (0–1), and weighted based on its influence on groundwater
recharge and storage.

The final **Groundwater Potential Index (GPI)** was computed through weighted overlay.

Maps were generated in both continuous and classified formats.

---

## Technologies Used
- **Python:** rasterio, numpy, matplotlib, geopandas  
- **Jupyter Notebook**  
- **DEM (30m)**, land cover, hydrography, geologic datasets  
- **GIS Processing:** Spatial clipping, raster standardization, MCA modelling  

