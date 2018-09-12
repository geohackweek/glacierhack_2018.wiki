**Digital Elevation Models**
DEMs are also known as geo-referenced raster images images of earth with embedded geospatial information. A common format is GeoTIFF. For the purpose of this project, we will use the Khumbu time series, which can be found at:

**WorldView/GeoEye DEM Time Series for Khumbu**
https://drive.google.com/drive/folders/0B5c3UTO8DDZwdmpYaFlXa1BkM0U?usp=sharing

Contents of dem_coreg subdirectory (output from pc_align co-registration):
- Co-registered DEMs at 2, 8 and 32 m posting: *_2m_trans.tif
- Shaded relief maps (illumination from NW, azimuth of 315 degrees): *_hs_az315.tif
- Multidirecitonal shaded relief maps: *hs_multi.tif

Example filename:
- 20161105_0448_1050010007140900_1050010007140B00-DEM_8m_trans.tif
- YYYYmmdd_HHMM_catalogid1_catalogid2

See NSIDC page for additional details: 
- https://nsidc.org/data/HMA_DEM8m_AT/versions/1#title0
- https://nsidc.org/data/HMA_DEM8m_CT/versions/1#title0
- https://nsidc.org/data/HMA_DEM8m_MOS/versions/1#title0

Composite DEM at 8-m posting for full area:
- hma_20170716_mos_8m_warp_dzfilt_0.00-100.00_gaussfill-tile-0.tif

**Links to subsets**  
32m resolution: https://drive.google.com/drive/folders/14xPvQ3xqk3ucXdlZKfcNFRreGukR0QkQ?usp=sharing

**Gallery showing all the available DEMs**
![DEM Time Series available](https://github.com/geohackweek/glacierhack_2018/blob/master/figures/dem_gallery.png)

**Glacier Shapefile**  
[Khumbu glacier shapefile](https://drive.google.com/open?id=124fWDIGBHo5LQgdRj4B4_MkjLEE111vr)