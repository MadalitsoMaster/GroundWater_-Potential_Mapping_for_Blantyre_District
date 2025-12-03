# Groundwater Potential Mapping for Blantyre District, Malawi

This project develops a groundwater potential map for Blantyre District using GIS, remote sensing, 
and multi-criteria analysis (MCA). A combination of terrain, geologic, hydrologic, and land surface 
parameters were integrated to generate both continuous (0–1) and classified (Very Low to Very High) 
groundwater potential maps.

The project demonstrates expertise in:
- Environmental GIS analysis
- Raster processing and spatial modelling
- Hydrogeological suitability mapping
- Remote sensing data integration
- Python-based spatial analysis

---

## Key Outputs
### 1. **Continuous Groundwater Potential Map**
- Scale: 0 (Very Low) to 1 (Very High)
- Shows hydrogeological gradients and recharge potential.

### 2. **Classified Groundwater Potential Map**
- Classes: Very Low, Low, Medium, High, Very High
- Suitable for planning boreholes, groundwater exploration, and WASH programmes.

Both maps are available `/both are uploaded/`.

---

## Method Summary

### 1. Criteria Used
Groundwater potential was modelled using five key factors:

| Factor | Description | Influence |
|--------|-------------|-----------|
| Slope | Terrain gradient | Controls infiltration and runoff |
| Drainage Density | Proximity to rivers and streams | Indicates recharge potential |
| Geology | Lithology and fractures | Controls water storage and movement |
| Land Use / Land Cover | Vegetation & impervious surfaces | Influences infiltration |
| Rainfall | Annual average | Governs potential recharge |

Each factor was reclassified, normalized (0–1), and weighted using an MCA approach.

---

## Technologies Used
- **Python:** rasterio, numpy, matplotlib, geopandas
- **Jupyter Notebook** for workflow documentation
- **GIS Data:** DEM, hydrography, land cover, geology
- **Machine-assisted classification** (normalized index)



