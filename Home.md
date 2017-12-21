- 原始数据
- [x] raster
- [x] srtm
- [ ] others

- 目标数据

- [x] WebMercator
- [ ] NDS
- [ ] Others

- 工作流
1. raster to mercator
- [x] t = CateyeMercator(out_root)
- [x] t.Process(imagefile, tilesize, tiledriver, tileext)

2. srtm to mercator
- [x] s = CateyeSrtm(srtm_root)
- [x] s.Process(work_root, minLon, minLat, maxLon, maxLat) to genarate
   * srtm_dem.vrt
   * srtm_colorshade.tif
- [x] t = CateyeMercator(srtm_dem_root)
- [x] t.Process(srtm_dem.vrt, tilesize, tiledriver, tileext)
- [x] t = CateyeMercator(srtm_colorshade_root)
- [x] t.Process(srtm_colorshade.tif, tilesize, tiledriver, tileext)


- 模块(参考)
1. basic：数据下载，解压等

2. drivers： the python files with the name "cateye" as beginning
- [x] cateye_srtm
- [x] cateye_mercator
- [ ] cateye_nds
- [ ] cateye_others

3. tools: the python files with the name "gdal"  as beginning
